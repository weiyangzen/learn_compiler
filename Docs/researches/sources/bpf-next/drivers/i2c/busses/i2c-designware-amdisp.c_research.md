# Research: sources/bpf-next/drivers/i2c/busses/i2c-designware-amdisp.c

Source group: `group-001908-b28d1be442a8`
Grouped report: `Docs/researches/groups/group-001908-b28d1be442a8_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-designware-amdisp.c`
- Purpose: AMD ISP-specific platform wrapper around the common Synopsys DesignWare I2C core.
- Important symbols/configuration: fixed driver name `amd_isp_i2c_designware`; `amd_isp_dw_i2c_get_clk_rate()` supplies a fixed 100 MHz input clock in kHz units; probe forces `ACCESS_POLLING` because the ISP wiring has no IRQ.
- Dependencies: layered on `i2c-designware-core.h` helpers (`i2c_dw_fw_parse_and_configure`, `i2c_dw_configure`, `i2c_dw_probe`, PM helpers), plus genpd/runtime PM.
- Integration role: provides the minimal resource mapping and PM glue needed to instantiate a DW adapter on AMD ISP hardware.
- Risks: all transfers rely on polling, so latency and timeout behavior come from the DW polling path; power sequencing mixes explicit `dev_pm_genpd_resume/suspend()` with runtime PM state manipulation, which is easy to regress if core PM assumptions change.
