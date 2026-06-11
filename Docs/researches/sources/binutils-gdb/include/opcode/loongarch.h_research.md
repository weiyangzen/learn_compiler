# Research: sources/binutils-gdb/include/opcode/loongarch.h

Source group: `group-000486-75cc03bfe142`
Grouped report: `Docs/researches/groups/group-000486-75cc03bfe142_research.md`

## `sources/binutils-gdb/include/opcode/loongarch.h`

- Purpose: shared LoongArch opcode/macro/parsing interface for assembler/disassembler code. It mixes low-level instruction bit tests with a higher-level textual operand-format system.
- Important symbols:
  - Opcode/mask constants such as `LARCH_MK_*` and `LARCH_OP_*`, with convenience recognizers like `LARCH_INSN_ADDI_D(insn)`.
  - Generic classifier macros: `LARCH_INSN_OPS`, `LARCH_INSN_ATOMIC_MEM`, `OUT_OF_RANGE`, register extractors `LARCH_GET_RD/RJ/RK`.
  - Core metadata: `typedef uint32_t insn_t;`, `struct loongarch_opcode`, `struct loongarch_ase`, and global options `LARCH_opts`.
- Dependencies and configuration:
  - Uses `<stdint.h>` and plain C/C++ guards only; the heavy coupling is logical rather than via many includes.
  - `struct loongarch_opcode.format` documents a mini-DSL for operands and relocatable immediates; that DSL is parsed by helpers like `loongarch_foreach_args`, `loongarch_check_format`, and macro-expansion helpers.
  - `loongarch_ASEs` plus `LARCH_opts` encode enabled ISA/ABI features such as `ilp32/lp64`, float mode, `lsx`, `lasx`, `lvz`, `lbt`, and LA expansion policy.
- Integration role:
  - The opcode table combines decode data (`match`, `mask`) and assembly syntax (`name`, `format`, `macro`, include/exclude feature masks).
  - `loongarch_ase` packages feature-gated opcode subsets and caches both a 16-way main-opcode disassembly hash and a GAS name hash.
  - Exported register-name arrays support multiple naming modes: normal, alias, deprecated alias, and CFI names for GPR/FPR/control classes.
- Risks:
  - The operand-format and macro systems are powerful but stringly typed; correctness depends on `format`, `macro`, include/exclude masks, and helper callbacks staying consistent.
  - `mask` has a documented convention (“high 1 byte is main opcode and it must be 0xf”); tools assuming that invariant will break if new encodings violate it.
  - `OUT_OF_RANGE` uses shifts on signed literals; callers must avoid invalid `bits`/`align` combinations.
  - `struct loongarch_ase` exposes internal hash-table state in a public header, so initialization ordering matters.
- Study notes: the file is best understood in two layers: raw bit-pattern recognizers for relaxation/patching, and a declarative opcode/operand DSL used by GAS/objdump.
