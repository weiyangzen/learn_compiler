# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/ahb.c

Source group: `group-002742-bee3e9afc54f`
Grouped report: `Docs/researches/groups/group-002742-bee3e9afc54f_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/ahb.c`
- Purpose: Wi-Fi 7 AHB-bus probe glue for platform devices matched by DT compatible string.
- Important symbols/config: `ath12k_wifi7_ahb_of_match` maps `qcom,ipq5332-wifi` and `qcom,ipq5424-wifi` to hardware revisions; `ath12k_wifi7_ahb_probe()` sets `userpd_id`, `scm_auth_enabled`, `target_mem_mode`, and `ab->hw_rev`, then calls `ath12k_wifi7_hw_init()`.
- Dependencies: platform bus, OF match data, generic ath12k AHB driver registration (`ath12k_ahb_register_driver()`), and Wi-Fi 7 arch hooks `ath12k_wifi7_arch_init/deinit`.
- Integration role: bus-specific front door for embedded SoCs; it adapts generic `ath12k_base` state to Wi-Fi 7 AHB variants before common hardware init runs.
- Risks: both IPQ5332 and IPQ5424 set `userpd_id = ATH12K_IPQ5332_USERPD_ID`; if distinct IDs are expected, this would be easy to miss. Probe assumes `platform_get_drvdata(pdev)` already contains a valid `ath12k_base`.
- Study notes: the driver object is an ath12k-specific wrapper (`struct ath12k_ahb_driver`), not a raw `platform_driver`, so registration flow lives outside this file.
