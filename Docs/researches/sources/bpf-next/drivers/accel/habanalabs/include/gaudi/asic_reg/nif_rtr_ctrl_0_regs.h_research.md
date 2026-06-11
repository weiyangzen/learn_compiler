# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nif_rtr_ctrl_0_regs.h

Source group: `group-000994-93100f3af718`
Grouped report: `Docs/researches/groups/group-000994-93100f3af718_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nif_rtr_ctrl_0_regs.h`
- Purpose: auto-generated register map for Gaudi `NIF_RTR_CTRL_0`; it exposes only `#define`d MMIO addresses, not field layouts or helper logic.
- Important symbols/configuration: `PERM_SEL`; `HBM_POLY_H3_0..27` and `SRAM_POLY_H3_0..14`; scrambling/rate-limit controls (`SCRAM_*`, `RL_*`); end-to-end sizing/counters (`E2E_*`); non-linear mapping tables (`NL_*`); access-range programming (`RANGE_SEC_*`, `RANGE_PRIV_*`, `*_HIT_*`); RGL tuning/state (`RGL_*`).
- Dependencies: plain C preprocessor include guard plus external code that knows register bitfields and performs MMIO writes/reads. This header alone does not describe semantics beyond names and absolute addresses.
- Integration role: provides the binary-stable address contract for RTR controller instance 0, covering roughly `0x386108` through `0x386CBC`. The naming suggests one complete block for permissioning, address remap/scrambling, telemetry, and range enforcement.
- Risks/study notes: no per-bit masks means callers must pair this with other register metadata; wrong include or wrong instance number would silently target another hardware block; because it is auto-generated, edits must happen at the generator/source, not here. Useful pattern: compare families across sibling headers, since offsets are identical and only the base block changes.
