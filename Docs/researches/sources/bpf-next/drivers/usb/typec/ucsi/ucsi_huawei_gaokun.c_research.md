# Research: sources/bpf-next/drivers/usb/typec/ucsi/ucsi_huawei_gaokun.c

Source group: `group-003466-0a7c709ecda3`
Grouped report: `Docs/researches/groups/group-003466-0a7c709ecda3_research.md`

## `sources/bpf-next/drivers/usb/typec/ucsi/ucsi_huawei_gaokun.c`
- Purpose: Huawei MateBook E Go EC-backed UCSI driver with extra EC-side USB/DP altmode handling and DP HPD bridge integration.
- Important symbols: `struct gaokun_ucsi` owns EC/UCSI/notifier/delayed registration state; `struct gaokun_ucsi_port` tracks per-port orientation, mux, DP pin assignment, HPD state, and optional DRM bridge; `gaokun_ucsi_notify()` multiplexes EC USB and UCSI events.
- Dependencies: Huawei EC platform API (`gaokun_ec_ucsi_*`), generic UCSI core, DP altmode constants, DRM DP HPD auxiliary bridges, child firmware nodes with `"reg"`.
- Integration role: normal UCSI read/write paths come from EC fixed-size buffers, while altmode state is refreshed from a sideband EC register (`gaokun_ucsi_reg`) and reflected through bridge HPD notifications plus orientation updates.
- Risks: `GET_IDX(updt)` uses `ffs()-1`, so zero `port_updt` yields `-1` and is handled indirectly; there is deliberate timeout-based fallback when USB events never arrive; notifier registration is delayed 3 seconds because early EC behavior is unreliable.
- Study notes: mode normalization rewrites Huawei-specific DP pin enums to generic `DP_PIN_ASSIGN_*` / `TYPEC_STATE_*`; `gaokun_ucsi_complete_usb_ack()` completes all ports after one USB event, matching the comment that USB notification unblocks all pending altmode enables.
