# Research: sources/bpf-next/drivers/accel/amdxdna/npu1_regs.c

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/amdxdna/npu1_regs.c`
- Purpose: NPU1 static register map, firmware path, runtime config defaults, DPM table, firmware feature table, and exported `dev_npu1_info`.
- Key symbols/config: `npu1_default_rt_cfg`, `npu1_dpm_clk_table`, `npu1_fw_feature_table`, `npu1_dev_priv`, BAR index/base constants.
- Dependencies/integration: selected by `(device=0x1502, rev=0x0)` in `amdxdna_pci_drv.c`; uses `npu1_set_dpm` and `aie2_ops`.
- Risks/study notes: feature support is firmware-minor-version dependent; `hwctx_limit` is only 6 here, materially different from later NPUs.
