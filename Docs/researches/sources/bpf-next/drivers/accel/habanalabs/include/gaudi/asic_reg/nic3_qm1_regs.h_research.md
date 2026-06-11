# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nic3_qm1_regs.h

Source group: `group-000993-f7563107bbca`
Grouped report: `Docs/researches/groups/group-000993-f7563107bbca_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nic3_qm1_regs.h`
Purpose: companion register map for `NIC3_QM1`, again auto-generated and intended as immutable generated source.

Important symbols/configuration: all groups from `NIC3_QM0` reappear unchanged in shape: global registers, four PQ slots, five CQ slots, CP messaging/LDMA/fences/barriers/debug, arbitration state/weights/credits, and final CGM/local-range/rate-limit/APB/error controls. Base window is `0xDA2000`, so this is the `QM1` sibling of the prior `QM0` instance.

Dependencies/integration role: instance-specific address source for shared QMAN/NIC3 driver routines. The inclusion guard `ASIC_REG_NIC3_QM1_REGS_H_` prevents multiple inclusion, but there is no other compile-time machinery.

Risks/study notes: the register list is wide and flat, so mistakes tend to be namespace/address selection errors rather than syntax errors. `CP_*` and `ARB_*` areas dominate the later part of the map, which is a useful study cue if tracing queue execution or arbitration issues in higher-level code.
