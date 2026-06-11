# Research: sources/bpf-next/drivers/i2c/busses/i2c-designware-master.c

Source group: `group-001908-b28d1be442a8`
Grouped report: `Docs/researches/groups/group-001908-b28d1be442a8_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-designware-master.c`
- Purpose: master-mode DW transfer engine, including timing computation, FIFO pumping, interrupt/polling completion, GPIO recovery setup, and AMD NAVI special handling.
- Important symbols/configuration: `i2c_dw_set_timings_master()` computes SS/FS/FP/HS counters; `i2c_dw_xfer_msg()` and `i2c_dw_read()` implement FIFO-based streaming; `i2c_dw_xfer_common()` splits transactions on `I2C_M_STOP`; `amd_i2c_dw_xfer_quirk()` is a separate polling path for `MODEL_AMD_NAVI_GPU`.
- Dependencies: uses common core helpers for locking, bus-idle wait, PM, controller init, and regmap access; optional GPIO descriptors/pinctrl/reset for recovery.
- Integration role: provides the actual `.xfer` implementation used by both PCI and platform DW adapters.
- Risks: message grouping is constrained by same-target-address and restart capabilities; timeout/error handling resets the controller aggressively; the AMD NAVI path is largely separate and only implements a subset of features, which is why protocol mangling is disabled for that model.
