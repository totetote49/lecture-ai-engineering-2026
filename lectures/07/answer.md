# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
Plan: 36 to add, 0 to change, 0 to destroy.

- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }

- STEP 4 の apply の最後の行：
Apply complete! Resources: 36 added, 0 changed, 0 destroyed.

- STEP 4 の `cloudfront_distribution_id`："E31G6K04U86BW3"

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

Bedrock response: {"output": {"message": {"content": [{"text": "そうなんですね！何か特別な理由があるんですか？何か嬉しいことが起きたんでしょうか？喜びや幸せを共有できると、より一層素晴らしい日になりますよ。今日はどんなことをして過ごす予定ですか？何か特別な計画があるなら、ぜひ教えてください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 5, "outputTokens": 67, "totalTokens": 72, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T04:54:51.425000+00:00 2026/12/06/[$LATEST]1672d6934f724da18b918aafbeba032b REPORT RequestId: 7406a145-e7e8-416a-abf2-1dc8ed76a6f7    Duration: 2886.91 ms    Billed Duration: 3223 ms        Memory Size: 128 MB       Max Memory Used: 90 MB  Init Duration: 335.21 ms

- 気づき・疑問：
設定頂いていたとは言え、数コマンド実行するだけでAWS環境にアプリを立ち上げられてしまうことに驚きました。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
　　動作：ログで時刻、使ったモデル、トークン数、実行時間などを確認
　　公開範囲：ログインせずにAPIを呼ぶと４０１（認証エラー）になった。メアドを登録した人のみしか使えない
　　構成：下表
	役割
①画面の配信（CDN）
②画面ファイルの保存
③利用者の認証
④API の入口
⑤アプリの処理
⑥回答の生成
⑦ログ
		
⑤data.archive_file.chat_lambda
⑤data.aws_caller_identity.current
①data.aws_cloudfront_cache_policy.caching_optimized
①data.aws_cloudfront_response_headers_policy.security_headers
⑥data.aws_iam_policy_document.chat_lambda_bedrock
⑤data.aws_iam_policy_document.lambda_assume_role
②data.aws_iam_policy_document.website_bucket
共通	data.aws_region.current
④aws_api_gateway_authorizer.cognito
④aws_api_gateway_deployment.chatbot
④aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]
④aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]
④aws_api_gateway_integration.chat_post
④aws_api_gateway_integration.options["chat"]
④aws_api_gateway_integration.options["root"]
④aws_api_gateway_integration_response.options["chat"]
④aws_api_gateway_integration_response.options["root"]
④aws_api_gateway_method.chat_post
④aws_api_gateway_method.options["chat"]
④aws_api_gateway_method.options["root"]
④aws_api_gateway_method_response.options["chat"]
④aws_api_gateway_method_response.options["root"]
④aws_api_gateway_resource.chat
④aws_api_gateway_rest_api.chatbot
④aws_api_gateway_stage.prod
①aws_cloudfront_distribution.website
①aws_cloudfront_origin_access_control.website
⑦aws_cloudwatch_log_group.chat_lambda
③aws_cognito_user.allowed[0]
③aws_cognito_user_pool.chatbot
③aws_cognito_user_pool_client.chatbot
⑤aws_iam_role.chat_lambda
⑥aws_iam_role_policy.chat_lambda_bedrock
⑤または⑦　aws_iam_role_policy_attachment.chat_lambda_basic
⑤aws_lambda_function.chat
⑤aws_lambda_permission.api_gateway
②aws_s3_bucket.website
②aws_s3_bucket_cors_configuration.website
②aws_s3_bucket_policy.website
②aws_s3_bucket_public_access_block.website
②aws_s3_object.config_js
②aws_s3_object.frontend["assets/index-CcxwEGk7.css"]
②aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]
②aws_s3_object.index_html

　　月額試算：
1. 1か月の想定質問数
　利用者 100人 × 1日 10回 × 20日 ＝ 20,000回 / 月

2. 1回あたりの入力・出力トークン数（ログの usage より）
　入力トークン数：5 tokens
　出力トークン数：67 tokens

3. 使用モデルの単価（Amazon Nova Lite / us.amazon.nova-lite-v1:0）
　入力単価：USD 0.06 / 1Mトークン（1トークンあたり USD 0.00000006）
　出力単価：USD 0.24 / 1Mトークン（1トークンあたり USD 0.00000024）

4. 推論の月額計算
　1回あたりの料金
　　入力：5 tokens × (0.06 ÷ 1,000,000) ＝ USD 0.0000003
　　出力：67 tokens × (0.24 ÷ 1,000,000) ＝ USD 0.00001608
1回合計：USD 0.00001638
月額合計（20,000回分）

20,000回 × USD 0.00001638 ＝ USD 0.3276（約 USD 0.33 / 1ドル150円換算で約 49円）

- AI ツールを使った箇所と、自分で確かめた範囲：
　　基礎の記録は自分で調べた後、AIで確認を実施
- 気づき・疑問：
　　今回は短文ベースで月額料金を計算回したが、仮に１回の入力トークン数が平均 500〜1,000 tokens に増えた場合でも、月額は約 USD 0.92 〜 USD 1.52（約140円〜230円）程度に収まることがわかった

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
Versions: 10 件を削除しました。
DeleteMarkers: 5 件を削除しました。
バケット simplechat-tfstate-770017446589-us-east-1 を削除しました。
