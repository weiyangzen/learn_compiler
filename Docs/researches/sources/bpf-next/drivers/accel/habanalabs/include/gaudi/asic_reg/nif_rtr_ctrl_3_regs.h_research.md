# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nif_rtr_ctrl_3_regs.h

Source group: `group-000994-93100f3af718`
Grouped report: `Docs/researches/groups/group-000994-93100f3af718_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nif_rtr_ctrl_3_regs.h`
- Purpose: auto-generated MMIO register address list for `NIF_RTR_CTRL_3`.
- Important symbols/configuration: `PERM_SEL` at `0x3B6108`; large table groups for `HBM_POLY_H3_*` and `SRAM_POLY_H3_*`; data-path controls via `SCRAM_*`, `RL_*`, `E2E_*`; routing/remap tables via `NL_*`; protection windows via `RANGE_SEC_*` and `RANGE_PRIV_*`; performance/governance via `RGL_*`.
- Dependencies: relies on surrounding Gaudi driver code to interpret these names and to provide low-level register I/O.
- Integration role: fourth RTR controller block definition with the same offset map as earlier instances, enabling shared code to swap only the register namespace/base.
- Risks/study notes: because only absolute addresses are present, reviewers cannot verify field widths or valid value ranges here. The `_AW` and `_AR` suffix split is important: write-address and read-address protection tables are separate and easy to confuse when auditing access-control setup.
