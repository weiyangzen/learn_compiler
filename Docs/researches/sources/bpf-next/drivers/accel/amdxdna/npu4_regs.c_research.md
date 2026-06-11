# Research: sources/bpf-next/drivers/accel/amdxdna/npu4_regs.c

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/amdxdna/npu4_regs.c`
- Purpose: NPU4 static register/feature definition and exported `dev_npu4_info`.
- Key symbols/config: `npu4_default_rt_cfg` adds preemption-related runtime config IDs; `npu4_dpm_clk_table`; `npu4_fw_feature_table` enables command, preempt, temporal-only, app-health, then all features for major 7.
- Dependencies/integration: selected by `(0x17f0, rev 0x10)` and uses `npu4_set_dpm`.
- Risks/study notes: multiple clock-gating config types are applied for one category; feature-table entries overlap by major/minor and accumulate feature bits in `aie2_check_protocol()`.
