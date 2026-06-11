# Research: sources/binutils-gdb/gdbserver/linux-arm-tdesc.cc

Source group: `group-000406-3b6524db9c52`
Grouped report: `Docs/researches/groups/group-000406-3b6524db9c52_research.md`

## `sources/binutils-gdb/gdbserver/linux-arm-tdesc.cc`
- Purpose: lazy cache for ARM/Linux target descriptions keyed by floating-point feature class.
- Important symbols/configuration: `tdesc_arm_list[ARM_FP_TYPE_INVALID]`; `arm_linux_read_description` creates descriptors with `arm_create_target_description(fp_type, false)` and Linux OSABI; expedited registers are fixed to `"r11"`, `"sp"`, `"pc"`.
- Dependencies: `linux-arm-tdesc.h`, `tdesc.h`, and `arch/arm.h` for `arm_fp_type` and descriptor construction.
- Integration role: called by `linux-arm-low.cc` after runtime feature detection so the rest of `gdbserver` can use a stable `target_desc *` representing the register file layout.
- Risks: `arm_linux_get_tdesc_fp_type` only recognizes descriptors from this cache; any externally created ARM tdesc returns `ARM_FP_TYPE_INVALID`. The cache is process-global static state.
- Study notes: this file is intentionally narrow. The key takeaway is that ARM FP register layout is abstracted through descriptor identity, not recomputed from register names each time.
