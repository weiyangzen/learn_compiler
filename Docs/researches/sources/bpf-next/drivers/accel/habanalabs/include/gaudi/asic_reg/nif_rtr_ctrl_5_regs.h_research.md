# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nif_rtr_ctrl_5_regs.h

Source group: `group-000994-93100f3af718`
Grouped report: `Docs/researches/groups/group-000994-93100f3af718_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nif_rtr_ctrl_5_regs.h`
- Purpose: same style header for `NIF_RTR_CTRL_5`, exporting register addresses for a fifth replicated RTR control unit.
- Important symbols/configuration: starts with `PERM_SEL 0x3D6108`; includes identical arrays/ranges for `HBM_POLY_H3_*`, `SRAM_POLY_H3_*`, `RL_*`, `E2E_*`, `NL_*`, `RANGE_SEC_*`, `RANGE_PRIV_*`, `RGL_*`, and per-channel HBM E2E counter wrap/count registers.
- Dependencies: no local code dependencies beyond C preprocessing; operational dependency is on external hardware-access code and semantics defined elsewhere.
- Integration role: maps the same functional register layout onto the `0x3D6xxx` region for instance 5. The repeated naming makes this usable in per-port/per-router initialization code with instance-specific include selection.
- Risks/study notes: the header mixes configuration registers and live counter/status registers in one flat namespace, so callers must know which are write-once, reset, or read-only. The `*_CTR_SET_EN`, `*_CTR_WRAP`, and `*_CTR_CNT` triplets are a good study anchor for the counter programming pattern.
