# Research: sources/bpf-next/drivers/clk/qcom/nsscc-ipq5424.c

Source group: `group-001160-b26fc0b2eef5`
Grouped report: `Docs/researches/groups/group-001160-b26fc0b2eef5_research.md`

## `sources/bpf-next/drivers/clk/qcom/nsscc-ipq5424.c`
- Purpose: NSS clock controller driver for IPQ5424, covering packet-processing/NSS, CE, EIP, PPE, UNIPHY port clocks, XGMAC PTP reference clocks, resets, and ICC clock-backed interconnect paths.
- Important symbols/configuration: parent maps `nss_cc_parent_map_[0-3]` select among XO, PLL-derived clocks, GPLL0 AUX, and UNIPHY RX/TX sources. `ftbl_nss_cc_port[1-3]_{rx,tx}_clk_src` are `freq_multi_tbl` tables, allowing one logical rate to be produced by multiple divider choices from live UNIPHY clocks. Divider stages like `nss_cc_port1_rx_div_clk_src` and `nss_cc_xgmac*_ptp_ref_div_clk_src` sit between source RCGs and branch outputs.
- Integration role: `nss_cc_ipq5424_clocks[]` exports DT clock IDs from `qcom,ipq5424-nsscc.h`; `nss_cc_ipq5424_resets[]` maps both block resets and per-clock ARES bits from `qcom,ipq5424-nsscc.h`; `icc_ipq5424_nss_hws[]` ties certain NSS clocks to interconnect paths, and `sync_state = icc_sync_state` finalizes ICC integration.
- Dependencies: depends on runtime PM and PM clock infrastructure in probe (`devm_pm_runtime_enable`, `devm_pm_clk_create`, `pm_clk_add("bus")`, `pm_runtime_resume_and_get`) before touching the controller. It also consumes DT-provided upstream clocks for PLL outputs and UNIPHY lanes.
- Risks: many branches use the same source clock, so rate changes via `CLK_SET_RATE_PARENT` can affect multiple consumers. The multi-frequency UNIPHY tables encode link-speed-dependent behavior in a compact form; mistakes there would break Ethernet lane rates even if register programming otherwise succeeds. Probe must resume the device before calling `qcom_cc_probe()`, so PM sequencing is part of functional correctness.
- Study notes: unlike the multimedia drivers, this file has no GDSCs but does integrate ICC hardware nodes directly into the clock descriptor. It is a compact example of how Qualcomm clock controllers also act as reset and interconnect clock providers, not just clock mux/divider registries.
