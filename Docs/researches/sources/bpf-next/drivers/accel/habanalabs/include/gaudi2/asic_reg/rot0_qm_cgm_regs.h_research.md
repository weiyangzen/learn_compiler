# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/rot0_qm_cgm_regs.h

Source group: `group-001006-3617432cca70`
Grouped report: `Docs/researches/groups/group-001006-3617432cca70_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/rot0_qm_cgm_regs.h`
Purpose: tiny address map for the rotator-0 QM clock-gating module (`QMAN_CGM`).

Important symbols/configuration: only three registers are exposed: `CFG`, `STS`, and `CFG1`.

Dependencies: likely consumed alongside `rot0_qm_regs.h` during power/performance tuning or bring-up. No masks are shown here, so field definitions live elsewhere.

Integration role: provides a minimal control/status surface for clock gating around the queue manager.

Risks: without masks in this subset, callers should not infer field layout. Incorrect CGM programming can stall the QM or defeat power saving.

Study notes: because the block is so small, it is probably a wrapper-level utility rather than part of the normal submission fast path.
