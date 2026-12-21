# 第十二週｜遞迴神經網路：30 分鐘血糖預測
- 姓名：曹閎勝　學號：412422024
- 資料：教學用模擬 CGM，5 分鐘一筆，14 天（訓練 10／驗證 2／測試 2 天）
- 任務：以過去 120 分鐘預測 30 分鐘後血糖

## 模型比較（測試集，mg/dL）

| 模型 | RMSE | MAE | Params |
|---|---|---|---|
| Naive (persistence) | 13.98 | 9.99 | 0 |
| SimpleRNN | 12.02 | 8.21 | 1121 |
| LSTM | 12.42 | 8.23 | 4385 |
| GRU | 11.4 | 7.72 | 3393 |

![CGM](w12_fig1_cgm.png)

![Learning curve](w12_fig2_learning_curve.png)

![Forecast](w12_fig3_forecast.png)

## 我的觀察
（請把上面的反思貼在這裡）