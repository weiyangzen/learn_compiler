# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nif_rtr_ctrl_6_regs.h

Source group: `group-000994-93100f3af718`
Grouped report: `Docs/researches/groups/group-000994-93100f3af718_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nif_rtr_ctrl_6_regs.h`
- Purpose: auto-generated absolute register map for `NIF_RTR_CTRL_6`.
- Important symbols/configuration: `mmNIF_RTR_CTRL_6_*` constants cover the full same schema as prior files, rooted at `0x3E6108`: permission selection, HBM/SRAM polynomial registers, scrambling and rate limiting, E2E controls and counters, non-linear SRAM/HBM bank and offset maps, secure/private range tables for AW and AR, hit registers, and RGL tuning/watchdog.
- Dependencies: external consumers must supply register access methods and any bitfield metadata; this file contributes only the numeric address layer.
- Integration role: final visible RTR controller instance in this subset; it preserves the same offsets as `_0` through `_5`, showing a repeated block design with a `0x100000` base stride between adjacent instances.
- Risks/study notes: these headers are low-level ABI material, so generated-address drift would break hardware programming even if C code still compiles. Best way to study is to learn one instance’s symbol families thoroughly, then treat the other six files as address-base variants of the same register block.
