# Research: sources/bpf-next/drivers/accel/amdxdna/npu5_regs.c

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/amdxdna/npu5_regs.c`
- Purpose: NPU5 register map/device info, largely reusing NPU4 tables and callbacks with a different firmware path and BAR naming.
- Key symbols/config: `npu5_dev_priv`, `dev_npu5_info`.
- Dependencies/integration: selected by `(0x17f0, rev 0x11)`; inherits `npu4_default_rt_cfg`, `npu4_dpm_clk_table`, `npu4_fw_feature_table`, and `npu4_set_dpm`.
- Risks/study notes: reuse reduces duplication but means any NPU5-specific deviation must be handled elsewhere; firmware path differs from NPU4.
