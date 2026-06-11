# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc5_qm_regs.h

Source group: `group-000999-cc638b7a681a`
Grouped report: `Docs/researches/groups/group-000999-cc638b7a681a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc5_qm_regs.h`
Auto-generated queue-manager address map for `TPC5_QM`. Structurally it matches `TPC4_QM` and differs primarily by base address placement.

Important symbols/configuration:
- Same subsystem partitioning as TPC4 QM: `GLBL_*`, `PQ_*`, `CQ_*`, `CP_*`, `ARB_*`, then CGM/local-range/rate-limit/indirect-gateway/error registers.
- Base addresses advance from `0xF08000` in TPC4 QM to `0xF48000` here, consistent with a per-TPC instance stride.

Dependencies/integration role:
- Provides the address constants needed by queue-management and work-submission code targeting TPC5.
- The layout strongly suggests common driver routines parameterized by TPC instance.

Risks:
- Every queue family is multiply indexed, and all indices are flattened into macro names, so accidental off-by-one or copy/paste errors are easy.
- Security/property/error registers are present, but this file alone does not tell the caller what safe values are.
- Misspelled legacy names like `CHOISE` should be considered stable API tokens, not mistakes to fix.

Study notes:
- Best read as the TPC5 instantiation of a standard QMAN register template.
- Comparing against `tpc4_qm_regs.h` is useful for confirming which differences are real hardware variation versus just instance base relocation; in this prompt, the visible layout is effectively identical.
