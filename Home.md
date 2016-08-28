# Biodiversity Analysis 程式介紹 #

程式 GitHub 首頁：https://github.com/yuwen41200/biodiversity-analysis

作者：陳耘志、蒲郁文  
授權條款：TBA

## 目標 ##

* 路殺資料分析

  農委會特有生物研究保育中心與中研院資訊所合作，進行台灣 [路殺](https://en.wikipedia.org/wiki/Roadkill) 資料的整理與 [網路平台](https://roadkill.tw/) 的架設。雖然目前該平台已經製作了 [多種資料分析與視覺化的介面](https://roadkill.tw/viz)，但我們希望能夠更進一步地探索、分析這些資料，例如：了解各物種間是否有 co-occurrence 的情形，以便探討物種「二次路殺」的可能。（註：當一生物為了掠食另一被路殺的生物的屍體而被路殺時，便稱為二次路殺。）

* 通用的分析工具

  我們希望我們開發的工具不只適用於路殺資料，還能適用於其他的生物觀測數據。[Darwin Core Archive (DwC-A)](https://en.wikipedia.org/wiki/Darwin_Core_Archive) 是全世界通用的生物多樣性資料標準，因此我們希望能先將我們既有的路殺資料轉換成 DwC-A 格式，再傳入我們開發的工具進行分析。我們開發的工具應該要對 DwC-A 標準有良好的支援，能夠正確地解析任何合乎 DwC-A 標準的檔案。
