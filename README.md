# Wi-Fi 6 (802.11ax) 逐包解剖與實體層互動大師教材 | Interactive Packet & PHY Masterclass

![Wi-Fi 6](https://img.shields.io/badge/IEEE-802.11ax%20(Wi--Fi%206)-0284c7?style=flat-square)
![Wireshark](https://img.shields.io/badge/Wireshark-Packet%20Analysis-1679a7?style=flat-square)
![Interactive](https://img.shields.io/badge/Format-Interactive%20HTML5-16a34a?style=flat-square)
![GitHub Pages](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-7c3aed?style=flat-square)

一份基於真實 **223,833 筆零掉包 5 GHz (Ch 44 · 160 MHz) 空口錄製** 所打造的 **10 大分頁互動式教學網頁**，從新手易懂的基礎名詞一路拆解到 RF 射頻架構、微秒級封包時序與多裝置共存實戰。

> **Live Interactive Guide (English / 繁體中文)**  
> An interactive, browser-based **IEEE 802.11ax (Wi-Fi 6) Wireshark packet analysis & RF/PHY masterclass** built from 223,833 real 5 GHz 160 MHz monitor-mode frames — covering **WPA3-SAE H2E**, **MSDU/A-MSDU/MPDU/A-MPDU/PSDU/PPDU**, **RTS/CTS (including no-TA CTS pitfalls)**, **asymmetric Rate Adaptation (2402 Mbps ↔ 34.4 Mbps)**, **4×2 Tx Beamforming (HE NDPA/NDP/BF Report)**, **Guard Interval (0.8 vs 1.6 µs)**, **LDPC**, **WMM EDCA**, **PMF (802.11w)**, and **multi-generation coexistence (Wi-Fi 4/5/6)**.

> **線上直接瀏覽（GitHub Pages）**：https://zonelincosmos.github.io/wifi6-masterclass/  
> *(註：本公開版已將真實 SSID、BSSID、裝置 MAC 位址與錄製檔名全面去識別化為 `Lab_WiFi6_AX` 與 `02:...` 範例位址，未包含任何原始 `.pcap` 檔或金鑰資訊。)*

## 10 大分頁內容一覽

1. **核心名詞：Type / BW / CBW / DBW**：PPDU 世代比較、160 MHz 8 通道動態縮寬模擬器、5 GHz Ch 44 頻譜定位、**SX LO 鎖定 5250 MHz ＋ 數位 NCO 頻移**與 CSI DC Null 原理、NAV 倒數計算。
2. **連線逐包解剖 (34 包)**：Probe → WPA3-SAE H2E → Association (AID) → Pre-EAPOL → 4-Way Handshake 微秒級逐步導覽。
3. **資料傳輸 (32 包)**：滿血 2402M 連發、Null 醒睡＋ACK、**MSDU / A-MSDU / MPDU / A-MPDU / PSDU / PPDU 六兄弟圖解**、5,458B A-MSDU 兩次漏 ACK → 現場降速 → `0xffff` 簽收實錄、**Wireshark `CTS/ACK` 無 TA 欄位排錯大坑**、**RTS/CTS 五大真實觸發時機**。
4. **Rate Adaptation (19 包)**：92 秒互動雙軸曲線、發射端獨立 RA 決策機制、互動式 `HE-SIG-A` 檢視器、**UL `20M 1SS (34.4M)` vs DL `160M 2SS (864.7M)` 不對稱秒收鐵證**。
5. **Beamforming (21 步)**：4×2 TxBF 四步驟視覺化、`HE NDPA` 為何採 VHT 39µs 封裝、走遠掉包 2.8 ms 緊急救援實況、**`HE NDP (純 PHY)` vs `HE Compressed BF Report (MAC 0x000e)` 與 Sniffer 差異釐清**。
6. **斷線終章 & PMF**：802.11 狀態機與 802.11w 受保護管理幀（防 Deauth 攻擊）。
7. **進階 PHY：GI / WMM / 熱力圖**：4,805 筆 UL RSSI×MCS×1SS×GI 2D 熱力圖、**GI `0.8 µs` vs `1.6 µs`（重傳率暴增 7 倍）選擇實證**、100% LDPC、互動式 WMM 四車道 EDCA 搶道模擬器。
8. **空口帳單 & 封包隱藏彩蛋**：管理／控制幀開銷拆解、互動 Goodput 計算機、AWDL / CF-End / BAR / Multi-BSSID 隱藏雙生 AP 彩蛋。
9. **多裝置共存生態圈 (15 包)**：Wi-Fi 4 / 5 / 6 跨世代共存、Intel `CF-End` 歸還 TXOP、IoT 網關 51 回合 2.015 秒 `ADDBA` 鬼打牆、廣播 6M 空口殺手與路人 Probe 風暴。
10. **兩次對比 & 10 題隨堂測驗**：兩次實測完整對照與互動測驗。

## 本機開啟方式
直接下載 `index.html`，以任一現代瀏覽器（Chrome / Edge / Safari / Firefox）雙擊開啟即可，支援深／淺色主題切換。
