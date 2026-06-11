# Research: sources/bpf-next/drivers/accel/amdxdna/aie2_pci.h

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/amdxdna/aie2_pci.h`
- Purpose: central hardware/driver header for AIE2-family devices, defining register access helpers, device-private state, runtime config categories, firmware feature flags, and exported subsystem entry points.
- Key symbols/config: BAR/offset macros (`SMU_REG`, `SRAM_GET_ADDR`, `AIE2_SRAM_OFF`, `AIE2_MBOX_OFF`), `amdxdna_dev_hdl`, `amdxdna_dev_priv`, `aie_metadata`, `rt_config`, `dpm_clk_freq`, `aie2_fw_feature_tbl`, `AIE2_FEATURE_ON()`, and PMF metric fallback macros.
- Dependencies/integration: glues PCI device info (`amdxdna_pci_drv.h`), mailbox transport, message layer, SMU/PSP/PM implementations, hwctx/cmd paths, and per-device register tables (`npu*_regs.c`).
- Risks/study notes: `feature_mask` is an `unsigned long` but feature helpers use bitmaps/`BIT_U64`, so width assumptions need checking on 32-bit builds; PMF fallback returns `-EOPNOTSUPP` while filling sentinel values, so callers must distinguish “unsupported” from real sensor values.
