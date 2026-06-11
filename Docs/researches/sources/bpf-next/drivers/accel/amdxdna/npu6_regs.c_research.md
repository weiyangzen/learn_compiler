# Research: sources/bpf-next/drivers/accel/amdxdna/npu6_regs.c

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/amdxdna/npu6_regs.c`
- Purpose: NPU6 register map/device info, again reusing NPU4-era config/DPM/feature tables.
- Key symbols/config: `npu6_dev_priv`, `dev_npu6_info`.
- Dependencies/integration: selected by `(0x17f0, rev 0x20)`; still points firmware path at `"amdnpu/17f0_10/"`.
- Risks/study notes: firmware path reuse stands out and should be confirmed against packaging expectations; otherwise structurally mirrors NPU5.
