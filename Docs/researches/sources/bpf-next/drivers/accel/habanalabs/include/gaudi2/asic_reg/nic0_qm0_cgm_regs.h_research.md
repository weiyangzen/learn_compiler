# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/nic0_qm0_cgm_regs.h

Source group: `group-001004-d15ef76d11b2`
Grouped report: `Docs/researches/groups/group-001004-d15ef76d11b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/nic0_qm0_cgm_regs.h`
Purpose: auto-generated register map for NIC0 queue manager clock-gating module (`QMAN_CGM`).

Important symbols/configuration: only three registers are exposed: `CFG`, `STS`, `CFG1`, suggesting simple enable/status/tuning control for QM clock gating.

Dependencies: standalone address definitions; likely paired with higher-level QM logic in `nic0_qm0_regs.h`.

Integration role: lets the driver manage or inspect queue-manager clock-gating around NIC submission/completion activity.

Risks: no masks are present here, so callers must know field layouts elsewhere or treat whole-register values opaquely.

Study notes: useful mostly as a satellite block; most functional QM programming is in `nic0_qm0_regs.h`.
