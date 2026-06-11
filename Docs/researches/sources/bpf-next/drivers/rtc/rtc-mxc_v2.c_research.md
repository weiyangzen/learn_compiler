# Research: sources/bpf-next/drivers/rtc/rtc-mxc_v2.c

Source group: `group-003146-5d99e4037694`
Grouped report: `Docs/researches/groups/group-003146-5d99e4037694_research.md`

## `sources/bpf-next/drivers/rtc/rtc-mxc_v2.c`
- Purpose: i.MX53 low-power SRTC driver with explicit LP-domain synchronization, alarm IRQs, and wake integration.
- Important symbols: `SRTC_LP*` register/bit definitions, `mxc_rtc_sync_lp_locked()`, `mxc_rtc_lock()`/`unlock()`, `mxc_rtc_wait_for_flag()`.
- Dependencies/integration: platform MMIO + clock + IRQ; DT match `fsl,imx53-rtc`; wake IRQ registered through PM helpers.
- Risks: `read_alarm()` reports `pending` but not `enabled`; time/alarm are stored as 32-bit seconds (`range_max = U32_MAX`), so no wider epoch support; correctness depends on clock enable/disable around every access.
- Study notes: writes must wait for several CKIL cycles because the block is asynchronous to the IP bus; probe explicitly exits init and non-valid states before registering the RTC.
