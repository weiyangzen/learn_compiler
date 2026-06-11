## `sources/binutils-gdb/opcodes/kvx-opc.c` (chunk `chunk-6e39b80296da-00008-of-00013`)

This chunk is a table-driven slice of KV3 v2 opcode definitions for the assembler/disassembler pipeline. Each entry binds an assembly mnemonic to one or more encoded words plus operand formatting and execution/bundling metadata. The visible region is heavy on MAU arithmetic, ALU min/max and bit ops, LSU store forms, and a few control/system instructions.

- **Purpose**
  - Describes how many KV3 v2 instructions encode and print: `.as_op` gives the mnemonic, `.codewords` gives opcode/mask/flag tuples, `.format` selects operand decoders/encoders, and `.fmtstring` defines assembly syntax.
  - Repeated families show the ISA’s systematic variant expansion: register-register, immediate, splat-immediate, and extended-immediate encodings all appear as separate rows.

- **Important symbols and configuration**
  - Common fields: `.wordcount`, `.coding_size`, `.bundling`, `.rclass`, `.fmtstring`.
  - Operand descriptors drive ABI-visible encoding layout: `kv3_v2_register{w,z,y,m,p,o,t,v}_opnd`, immediate fragments like `signed10`, `signed16`, `upper27_lower5`, `upper27_lower10`, `extend27_upper27_lower10`, `offset27`, `extend27_offset27`, and modifiers like `splat32`, `doscale`, `lsucond`, `lsomask`.
  - Encoding flags distinguish mode and extension words: `kvxOPCODE_FLAG_MODE64`, `kvxOPCODE_FLAG_MODE32`, `kvxOPCODE_FLAG_IMMX0`, `kvxOPCODE_FLAG_IMMX1`, plus unit tags such as `kvxOPCODE_FLAG_MAU`, `ALU`, `LSU`.
  - `.bundling` couples instructions to issue/resource classes such as `Bundling_kv3_v2_MAU`, `..._TINY`, `..._LITE`, `..._LSU`, `..._BCU`, with matching `Reservation_*` enums.

- **Visible instruction families**
  - **MAU multiply/accumulate/subtract families**: `madd*`, `mul*`, `msbf*`, `mm212w`/`mma212w`/`mms212w`; these use `registerm/registerp/registero` forms and often reserve MAU auxiliary resources.
  - **ALU compare/min/max/bitwise families**: `max*`, `min*`, `nand*`, `neor*`, `nior*`, `sbf*`, `sbfx*`, `sbmm8`, `sbmmt8`, shifts/rotates like `rol*`, `ror*`, `sll*`, `sls*`, `slus*`.
  - **Literal/materialization/control**: `make`, `pcrel`, `nop`, `ret`, `rfe`, `sleep`, `scall`, `set`, `rswap`.
  - **Stores**: `sb`, `sh`, `sd`, `so` with short/extended offsets, scaled addressing, and conditional or masked forms.

- **Dependencies and integration role**
  - This file depends on operand descriptor objects and bundling/reservation enums defined elsewhere in the opcode backend; this chunk only references them.
  - The table likely feeds both encoding and decoding, because each row contains both bit masks and human-readable operand formatting.
  - Same mnemonic appearing multiple times is intentional overload resolution. Selection depends on operand kinds and immediate width, not on mnemonic alone.

- **Risks**
  - High duplication means easy drift between sibling variants. For example, many instructions have 32-bit, 64-bit, and 96-bit forms that must keep masks, operand fragments, and bundling classes aligned.
  - Immediate-extension rows are fragile: the split between base word and `IMMX0`/`IMMX1` extension words must match the operand descriptor exactly.
  - Because many rows differ only by a few opcode bits, mask collisions or overly broad masks would silently break decode priority.
  - System/control ops like `set`, `rswap`, `scall`, `rfe`, `sleep` reuse identical opcode skeletons with different operand descriptors/bundling classes, so operand classification bugs would mis-disassemble privileged instructions.

- **Study notes**
  - Read entries as a schema: mnemonic -> encoding words -> functional unit -> operand layout -> printed syntax.
  - The suffixes are meaningful and consistent in this chunk: `simple` is single-word, `double` adds one extension word, `triple` adds two; `w032`/`w064` indicate immediate width handling.
  - For LSU ops, compare `sb`/`sh`/`sd`/`so` side by side: the addressing templates stay stable while opcode prefixes and store-value operand classes change.
  - For ALU/MAU families, compare one mnemonic across variants, e.g. `maxd`, `maddwd`, `muluwd`, to see how register vs immediate encodings are represented structurally rather than procedurally.
