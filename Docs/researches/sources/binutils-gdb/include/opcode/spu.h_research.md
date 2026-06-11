# Research: sources/binutils-gdb/include/opcode/spu.h

Source group: `group-000489-8fac3c289394`
Grouped report: `Docs/researches/groups/group-000489-8fac3c289394_research.md`

## `sources/binutils-gdb/include/opcode/spu.h`
- Purpose: SPU public opcode definitions wrapping the X-macro instruction list and exposing decode helpers. It defines instruction/argument format enums, instruction IDs, and low-level bit extraction macros.
- Important symbols: `spu_iformat`, `spu_aformat`, `enum spu_insns` generated from `spu-insns.h`, `struct spu_opcode`, and extraction macros like `DECODE_INSN_RT`, `DECODE_INSN_I16`, `DECODE_INSN_I9a/I9b`. `SIGNED_EXTRACT` / `UNSIGNED_EXTRACT` are generic field helpers.
- Dependencies/integration/risks: directly includes `"opcode/spu-insns.h"` under temporary macro definitions, so the enum order is mechanically tied to that catalog. The decoding macros are straightforward but easy to misuse because different immediates reuse overlapping bit positions with format-specific sign conventions.
