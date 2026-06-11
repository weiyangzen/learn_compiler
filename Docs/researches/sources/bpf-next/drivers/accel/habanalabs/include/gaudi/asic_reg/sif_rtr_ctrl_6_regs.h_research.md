# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/sif_rtr_ctrl_6_regs.h

Source group: `group-000996-a0fece11c2de`
Grouped report: `Docs/researches/groups/group-000996-a0fece11c2de_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/sif_rtr_ctrl_6_regs.h`
Auto-generated address map for `SIF_RTR_CTRL_6`, again implemented as a flat list of `#define` constants. There is no executable logic here; correctness is entirely in the numeric mapping.

The same functional clusters recur: `PERM_SEL`; HBM/SRAM `POLY_H3_*` tables; scrambling enables; `RL_*` control/status registers for HBM/PCI/SRAM; `E2E_*` write/read sizing and counters, including per-HBM-channel wrap/count registers; non-linear selection and offset tables; large `RANGE_SEC_*` and `RANGE_PRIV_*` windows for both `AW` and `AR`; hit-report registers; and `RGL_*` configuration. The per-channel HBM counter registers near the end are notable because they expose finer-grained instrumentation than the earlier global `E2E_*` controls.

Integration role is the same as the other SIF router control headers: provide exact MMIO constants for driver code targeting hardware instance 6. Dependencies are implicit on the Gaudi ASIC documentation/generator pipeline rather than on C source. Risks: manual edits would be unsafe, and any consumer that hardcodes arithmetic over these constants instead of using the named macros would be fragile against regenerated layouts. Study note: instance 6 preserves the same schema and `0x100000` base-step pattern, so it is best understood as another lane of a replicated hardware block, not a unique design.
