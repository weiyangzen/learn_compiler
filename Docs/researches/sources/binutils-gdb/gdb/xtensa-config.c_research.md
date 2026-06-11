# Research: sources/binutils-gdb/gdb/xtensa-config.c

Source group: `group-000403-a0674f51b788`
Grouped report: `Docs/researches/groups/group-000403-a0674f51b788_research.md`

## `sources/binutils-gdb/gdb/xtensa-config.c`
- Purpose: static Xtensa architecture configuration data, likely generated, defining register masks and the register map consumed by Xtensa support code.
- Important symbols: `XTENSA_CONFIG_VERSION 0x60`; `xtensa_mask0`..`xtensa_mask15` describe masked subregister views; `xtensa_rmap[]` is the master register table built with `XTREG(...)` entries for PC, AR registers, special registers, masked pseudo-registers, and terminator `XTREG_END`.
- Dependencies/integration: consumed by Xtensa target-dependent code via `xtensa-config.h` and `xtensa-tdep.h`; the `XTREG` macro encodes offsets, bit sizes, target numbers, flags, coprocessor/group/type metadata, and optional masks.
- Risks: table-driven config is brittle to manual editing; any mismatch between these generated numbers and the actual Xtensa core configuration will corrupt register numbering/layout across the debugger.
- Study notes: treat this as data, not logic. The key study task is understanding the schema of each `XTREG` field and how masked registers overlay base registers like `ps`, `litbase`, or TLB-related registers.
