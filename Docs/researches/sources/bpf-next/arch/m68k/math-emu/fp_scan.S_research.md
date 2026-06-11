# Research: sources/bpf-next/arch/m68k/math-emu/fp_scan.S

Source group: `group-000763-70319ecea3ef`
Grouped report: `Docs/researches/groups/group-000763-70319ecea3ef_research.md`

## `sources/bpf-next/arch/m68k/math-emu/fp_scan.S`
Main FP instruction fetch/decode/dispatch engine. It reads opcodes from user memory, distinguishes conditional/move/general instruction classes, fetches source operands in many formats into temporary `fp_ext` storage, selects the destination FP register, dispatches through a large opcode jump table, and installs final-rounding return addresses for precision-specific opcodes. This is the emulator control core; risks are decode-table completeness and the many direct user-memory accesses guarded only by the access-fault trampolines.
