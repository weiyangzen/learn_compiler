# Research: sources/binutils-gdb/opcodes/ia64-opc-i.c

Source group: `group-000551-ed87c7765c39`
Grouped report: `Docs/researches/groups/group-000551-ed87c7765c39_research.md`

## `sources/binutils-gdb/opcodes/ia64-opc-i.c`
Purpose: source opcode table for IA-64 I-unit instructions.

Important symbols/configuration:
- Macro set defines a wide variety of bitfield constructors for integer/extract/test/permute forms (`bX3`, `bX6`, `bZa`, `bZb`, etc.).
- `ia64_opcodes_i[]` includes control-like ops (`break.i`, `nop.i`, `chk.s.i`), multiple `mov` forms, zero/sign extension, deposit/extract/shift families, predicate test instructions (`tf*`, `tbit*`, `tnat*`), and multimedia/permutation ops (`mix*`, `pack*`, `unpack*`, `pmpy*`, `mux*`, `pshr*`, `pshl*`, `popcnt`, `clz`).
- `FULL17` is a mask helper used to define a pseudo `mov` variant with a deliberately duplicated constant expression.

Dependencies:
- `ia64-opc.h` for operand IDs and flags such as `PSEUDO`, `LEN_EQ_64MCNT`, `X_IN_MLX`.

Integration role:
- Supplies the dense I-unit source descriptions that later drive both mnemonic compaction and dependency classification.

Risks:
- The comment “Don’t remove one of the seemingly redundant `FULL17`-s” signals non-obvious encoding requirements; cleanup here can break matching.
- Many `mov` forms are overloaded across branch, predicate, IP, AR, and immediate movement; class matching in `ia64-gen.c` depends on these exact operand shapes.
- Test instruction families are encoded with paired predicate outputs and lots of pseudo inversions, so operand-order mistakes are easy.

Study notes:
- This file shows how IA-64 uses mnemonic families plus completers instead of separate opcodes for many predicate/test operations.
- The packed integer/media instructions here complement the A-unit SIMD-like forms rather than replacing them.
