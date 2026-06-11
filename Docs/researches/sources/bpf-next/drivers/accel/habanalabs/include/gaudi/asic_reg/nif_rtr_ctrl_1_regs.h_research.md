# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nif_rtr_ctrl_1_regs.h

Source group: `group-000994-93100f3af718`
Grouped report: `Docs/researches/groups/group-000994-93100f3af718_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nif_rtr_ctrl_1_regs.h`
- Purpose: same auto-generated register-address header for `NIF_RTR_CTRL_1`, i.e. RTR controller instance 1.
- Important symbols/configuration: same families as instance 0, with instance-local absolute addresses starting at `mmNIF_RTR_CTRL_1_PERM_SEL 0x396108`; notable grouped areas are `HBM_POLY_H3_*`, `SRAM_POLY_H3_*`, `RL_*`, `E2E_*`, `NL_*`, `RANGE_SEC_*`, `RANGE_PRIV_*`, and `RGL_*`.
- Dependencies: consumers must already know field encodings and access ordering; this file contributes address constants only.
- Integration role: instance-specific address map for the second RTR block, spanning about `0x396108` to `0x396CBC`. It preserves the same offset schema as `_0`, implying a replicated hardware block layout.
- Risks/study notes: easiest failure mode is using `_1` constants when programming another controller. Since there are many numbered arrays (`*_0..15`, `*_0..27`), off-by-one mistakes are plausible. Study by aligning names with `_0`; only the high address prefix changes by `0x100000`.
