# Research: sources/binutils-gdb/opcodes/m32c-opc.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/opcodes/m32c-opc.h`
Chunk count: 5

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/m32c-opc.h/chunk-b0820efb00f5-00001-of-00005_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/m32c-opc.h/chunk-b0820efb00f5-00002-of-00005_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/m32c-opc.h/chunk-b0820efb00f5-00003-of-00005_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/m32c-opc.h/chunk-b0820efb00f5-00004-of-00005_research.md` |
| 5 | 1048576-1132899 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/m32c-opc.h/chunk-b0820efb00f5-00005-of-00005_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-b0820efb00f5-00001-of-00005`

## `sources/binutils-gdb/opcodes/m32c-opc.h`

This is a machine-generated CGEN opcode header for the M32C target in binutils/GDB. In the visible chunk, its main role is to establish frontend configuration for CGEN-based assemble/disassemble support and to define the large `enum cgen_insn_type` namespace that gives every concrete M32C instruction encoding/form a stable symbolic ID.

Important visible symbols/configuration:
- Include guard `M32C_OPC_H` and `extern "C"` wrapper indicate this header is shared across C/C++ consumers.
- Dependencies are CGEN runtime headers: `cgen/basic-modes.h` and `cgen/basic-ops.h`, needed for generated semantic machinery such as `ext`/`trunc`.
- Disassembly hashing is intentionally disabled as a discriminator: `CGEN_DIS_HASH_SIZE 1` and `CGEN_DIS_HASH(buf, value) 0`. The comment explains this is because operand bits consume too much of the opcode space for the default hash to be useful.
- `CGEN_VERBOSE_ASSEMBLER_ERRORS` and `CGEN_VALIDATE_INSN_SUPPORTED` enable stricter/clearer assembler behavior.
- `extern int m32c_cgen_insn_supported (CGEN_CPU_DESC, const CGEN_INSN *);` is the visible feature/support gate used when validating whether a decoded/generated instruction is supported for the selected CPU descriptor.
- Assembler-side mnemonic hashing is large and target-specific: `CGEN_ASM_HASH_SIZE 0xffff` and `CGEN_ASM_HASH(mnem) m32c_asm_hash((mnem))`; the hash implementation is not visible here.

The huge `cgen_insn_type` enum is the core data payload in this chunk. Each constant names one exact instruction form, not just a mnemonic. The names encode operation, width, encoding style, and operand addressing modes, e.g. patterns like:
- operation/family: `EXTZ`, `EXTS`, `XOR`, `TST`, `SUBX`, `STZ`, `STNZ`, `SHL`, `SHA`, `ROT`, `RORC`, `ROLC`, `PUSH`, `POP`, `OR`, `SBB`
- operand width/domain: `16`, `32`, `B`, `W`, `L`
- encoding style: `PREFIXED`, `UNPREFIXED`, `BASIC`, `IMM_G`, `IMM4_Q`
- addressing forms: `RN_DIRECT`, `AN_DIRECT`, `AN_INDIRECT`, `AN_RELATIVE`, `SB_RELATIVE`, `FB_RELATIVE`, `ABSOLUTE`

Integration role:
- Other generated opcode/assembler/disassembler tables almost certainly index by these enum values.
- The support validator and CGEN decode/encode paths use these IDs to map binary encodings to semantic/printing logic.
- Because the names distinguish addressing forms explicitly, this enum is also a compact catalog of the target’s instruction-form explosion.

Risks and maintenance notes:
- The file is marked `DO NOT EDIT`; manual changes will be overwritten by CGEN regeneration.
- Enum values are positional. Reordering or generation drift can break consumers that persist or assume numeric enum identities.
- The single-bucket disassembly hash likely trades lookup speed for correctness/simplicity; performance-sensitive decode paths depend heavily on later filtering.
- The identifiers are extremely long and numerous, which increases compile-time pressure and makes debugging/switch statements noisy.
- This chunk is only a partial view and ends mid-enum, so any downstream declarations, helper macros, or table prototypes are not visible here.

Study notes:
- Read these enum names as a grammar for M32C encodings: mnemonic -> data width -> encoding prefix state -> source form -> destination form.
- `AN/SB/FB` relative forms appear repeatedly; they are worth mapping first because they dominate addressing-mode combinations.
- The presence of both `BASIC` and fully elaborated forms suggests CGEN emits compact register/direct cases separately from displacement/absolute forms.
- For repository research, pair this header with the generated opcode tables and any `m32c_asm_hash`/support-check implementation to understand how these IDs are consumed.

### Chunk 2: `chunk-b0820efb00f5-00002-of-00005`

## Chunk `sources/binutils-gdb/opcodes/m32c-opc.h` (partial)

This chunk is a dense catalog of `M32C_INSN_*` symbolic instruction variants for the M32C target. It does not show executable logic; instead it enumerates opcode/form identifiers across many operand-size and addressing-mode combinations. The visible families include `OR`, `NOT`, `NEG`, `MULU`, `MUL`, `MOVX`, `MOVA`, `MOV`, and `MIN`.

Important visible naming structure:
- Operation and width: `OR32_W`, `OR16_B`, `MOV32_L`, `MIN32_W`, etc.
- Source/destination typing: `SRC16`, `SRC32`, `DST16`, `DST32`.
- Addressing/encoding mode tokens: `RN_DIRECT`, `AN_DIRECT`, `AN_INDIRECT`, `AN_RELATIVE`, `SB_RELATIVE`, `FB_RELATIVE`, `ABSOLUTE`.
- Encoding-width/prefix markers: `16_8`, `16_16`, `16_24`, `24_8`, `24_16`, `24_24`, `32_8`, `40_16`, `48_24`, plus `PREFIXED` vs `UNPREFIXED`.
- Data-class suffixes: `QI`, `HI`, `SI`, and special immediate/address forms like `IMM_G`, `IMM_S`, `IMM_Z`, `IMM4_Q`, `S_IMM8`, `MOVA_SI`.
- Register fragments and special operands appear explicitly in names: `R0L`, `R0H`, `R1L`, `A0`, `A1`, `R3R1`, `R2R0`, `DSPSP`.

Dependencies and integration role:
- This header chunk is effectively a shared vocabulary for the M32C opcode layer. Other encoder/decoder, assembler, disassembler, or table-driven opcode-selection code will depend on these exact identifiers and likely their declaration order.
- The identifiers encode operand form metadata directly in the symbol name, so downstream code can map instruction semantics to specific storage/addressing combinations without extra schema visible here.

Risks:
- The file is highly repetitive and appears to encode a large Cartesian product of operand forms; that makes omissions, duplicates, and ordering-sensitive regressions easy to introduce.
- Because the semantic differences live mostly in naming, small token changes like `SB_RELATIVE` vs `FB_RELATIVE` or `QI` vs `HI` are easy to misread.
- Numeric enum values are not visible in this chunk, so any consumer relying on stable ordering would be fragile.

Study notes:
- Read these symbols as structured records rather than flat names: `OP` + `size` + `encoding width` + `src mode` + `dst mode`.
- Group by family first (`MOV*`, `MUL*`, `MIN*`), then by width (`B/W/L`), then by prefix and addressing-mode axes.
- Special-case instruction groups worth separate attention are the split-byte movers (`MOVHH/MOVHL/MOVLH/MOVLL`), address movers (`MOVA*`), stack/displacement forms (`DSPSP`), and immediate-class variants (`IMM_G`, `IMM_S`, `IMM_Z`, `IMM4_Q`).

### Chunk 3: `chunk-b0820efb00f5-00003-of-00005`

**Chunk Notes**  
Source: `sources/binutils-gdb/opcodes/m32c-opc.h`  
This chunk is a partial view of what appears to be a very large comma-separated instruction/form identifier list, likely an enum or similar ID registry for M32C opcode variants. The visible content is almost entirely symbolic names; there is no executable logic in this slice.

**Purpose**
This section appears to define unique IDs for concrete M32C instruction encodings split by:
- operation family: `MIN32`, `MAX32`, `STE`, `LDE`, `STC`, `LDC`, `JSRI`, `JMPI`, `INDEX*`, `INC`, `DEC`, `SUB`, `DSUB`, `DSBB`, `DIV*`, `CMP*`
- data width / mode-like suffixes: `QI`, `HI`, `SI`
- addressing forms: `RN_DIRECT`, `AN_DIRECT`, `AN_INDIRECT`, `AN_RELATIVE`, `SB_RELATIVE`, `FB_RELATIVE`, `ABSOLUTE`
- encoding/prefix shape: `PREFIXED`, `UNPREFIXED`, and numeric layout markers such as `24_8`, `24_16`, `24_24`, `16_8`, `16_16`, `16_24`, `32`, `40`, `48`

The naming suggests each symbol stands for one exact operand/encoding combination, not just one mnemonic.

**Important Symbol Patterns**
The visible identifiers are highly structured. Common fields include:
- opcode family first: `M32C_INSN_SUB32_W_...`, `M32C_INSN_DIVU16_B_...`
- explicit source/destination roles: `SRC32_...`, `DST32_...`, `SRCDST16_...`
- operand storage classes:
  - register-like: `RN_DIRECT`, `AN_DIRECT`, `AN_INDIRECT`, `R0`, `R0L`, `R0H`
  - control/special registers: `CR1`, `CR2`, `CR3`, `PC`
- memory addressing classes:
  - frame/base relative: `SB_RELATIVE`, `FB_RELATIVE`
  - address-register relative: `AN_RELATIVE`
  - `ABSOLUTE`
- encoding width markers:
  - `16_8`, `16_16`, `16_24`, `24_8`, `24_16`, `24_24`
  - these likely describe opcode/immediate/displacement field sizes or total instruction layouts
- mode suffixes:
  - `QI`, `HI`, `SI` match GCC/binutils mode naming conventions for 8/16/32-bit quantities
- special compressed/derived forms:
  - `BASIC`
  - `IMM_G`, `IMM_S`
  - `S_DERIVED`

Visible families worth noting:
- arithmetic/comparison saturation/borrow variants: `SUB`, `DSUB`, `DSBB`, `CMP`, `CMPX`
- control transfer indirect forms: `JSRI*`, `JMPI*`
- register/control-register transfer: `STC*`, `LDC*`
- extended load/store: `STE*`, `LDE*`
- indexed addressing helpers: `INDEXWS32`, `INDEXWD32`, `INDEXLS32`, `INDEXLD32`, etc.
- divide variants split by signedness and width: `DIV`, `DIVU`, `DIVX`

**Dependencies**
From this chunk alone, the main dependency is on a rigid naming convention shared across the opcode subsystem. The identifiers clearly encode architecture concepts from:
- M32C register classes and addressing modes
- GCC/binutils machine-mode abbreviations (`QI`/`HI`/`SI`)
- prefix-state distinctions (`PREFIXED`/`UNPREFIXED`)

Because only symbolic IDs are visible here, this slice likely depends on adjacent declarations or tables elsewhere in the header/source that map these IDs to actual encodings, operand printers, parsers, or semantic handlers.

**Integration Role**
This looks like a central normalization layer for the M32C backend: every concrete opcode/addressing combination gets a distinct symbolic handle. In assembler/disassembler tooling, that kind of ID space is typically used to:
- drive decode/encode tables
- select operand parsing/printing rules
- distinguish prefixed vs unprefixed instruction forms
- keep binary-tooling logic table-driven instead of branching on free-form strings

The scale of the list suggests the backend models the ISA as a Cartesian product of mnemonic × width × addressing mode × encoding form.

**Risks**
- High maintenance burden: the list is extremely repetitive and easy to corrupt by manual editing.
- Ordering sensitivity: if these are enum constants, consumers may rely on stable numeric ordering.
- Audit difficulty: subtle typos in long names could silently misroute an encoding.
- Combinatorial drift: adding a new addressing form or operand class likely requires many parallel additions.
- Partial-view limitation: this chunk does not show comments, grouping markers, generation source, or any validation helpers.

**Study Notes**
- Read these names left to right as a schema, not as prose: opcode -> width/mode -> encoding form -> source operand form -> destination operand form.
- `PREFIXED` vs `UNPREFIXED` appears fundamental; trace that distinction first when studying the decoder.
- The numeric tuples (`24_8`, `16_16`, `40`, `48`) are likely key to understanding instruction-format families.
- If researching behavior, group by mnemonic family rather than reading linearly; the raw list is too repetitive.
- This chunk looks like generated or mechanically-expanded data. If generation scripts exist elsewhere, those are likely the real maintenance surface.

### Chunk 4: `chunk-b0820efb00f5-00004-of-00005`

## `sources/binutils-gdb/opcodes/m32c-opc.h`

This chunk is a dense run of comma-separated `M32C_INSN_*` symbols, likely part of a large enum or table initializer defining canonical instruction-form IDs for the M32C target. The visible span covers a broad middle section of the opcode space: compare families (`CMP32_*`, `CMP16_*`), bit-manipulation/test families (`BXOR*`, `BTST*`, `BSET*`, `BCLR*`, `BAND*`, etc.), logical ops (`AND*`), adjust/add-with-variants (`ADJNZ*`, `ADDX*`, `ADD*`, `ADC*`, `DADC*`, `DADD*`), and their immediate forms. The file’s purpose in this span is not executable logic but exhaustive naming of instruction encodings and operand/addressing combinations, which is ABI/binary-tooling-critical because assemblers/disassemblers need a unique symbolic handle for each legal encoding variant.

Important visible structure is encoded directly in the symbol names. Width/type markers include `B`, `W`, `L`, and forms like `QI`, `HI`, `SI`; encoding/format markers include `BASIC`, `IMM4_Q`, `IMM_G`, `IMM_S`, `UNPREFIXED`, `PREFIXED`; addressing markers include `RN_DIRECT`, `AN_DIRECT`, `AN_INDIRECT`, `AN_RELATIVE`, `SB_RELATIVE`, `FB_RELATIVE`, and `ABSOLUTE`; displacement/immediate sizes appear as numeric segments such as `16_8`, `16_16`, `16_24`, `24_8`, `24_16`, `24_24`, `32`, `40`, `48`. Study note: the naming scheme is the real schema here. It appears to encode opcode family, operand width, encoding length, prefix state, source operand class, and destination operand class in a fixed token order. Understanding that grammar is the key to navigating the file.

Dependencies and integration role are implicit rather than explicit in this chunk: these identifiers only matter if other opcode-generation/lookup code uses exactly the same names/order. The main risk is maintenance fragility. This is highly repetitive, with thousands of near-duplicate forms differing by one token (`SB_RELATIVE` vs `FB_RELATIVE`, `QI` vs `HI`, `24_16` vs `24_24`, etc.), so any manual edit can silently misalign instruction IDs or omit a legal addressing form. Another risk is that the semantic distinction between `PREFIXED` and `UNPREFIXED` families, or between “basic” and displacement-bearing forms, is represented only in naming, making reviews difficult without tooling. For study, treat this as declarative opcode inventory rather than algorithmic code: group symbols by mnemonic family first, then by prefix state, then by operand/addressing suffixes.

### Chunk 5: `chunk-b0820efb00f5-00005-of-00005`

## `sources/binutils-gdb/opcodes/m32c-opc.h`

This chunk is the tail of the M32C opcode-definition header, centered on two things: the end of the `CGEN_INSN_TYPE` instruction-id enum and the operand field container `struct cgen_fields`. It appears to be CGEN-generated metadata rather than handwritten logic.

Purpose:
- `CGEN_INSN_TYPE` assigns stable enum IDs to every recognized M32C instruction form visible here, including a very large cross-product of `ADD*`, `ADCF*`, `ABS*`, control-flow, stack, and system instructions.
- The long enum names encode mnemonic, operand width, encoding size, prefix state, and addressing modes directly in the identifier.
- `struct cgen_fields` is the decoded/encodable operand payload used before insertion or after extraction of instruction bits.

Important symbols/configuration:
- `CGEN_INSN_TYPE`: visible tail includes hundreds of concrete instruction variants plus pseudo/sentinel entries like `M32C_INSN_SRCIND`, `M32C_INSN_DESTIND`, and `M32C_INSN_SRCDESTIND`.
- `#define CGEN_INSN_INVALID M32C_INSN_INVALID`: establishes the invalid/sentinel opcode ID.
- `#define MAX_INSNS ((int) M32C_INSN_SRCDESTIND + 1)`: total instruction count is derived from the final enum member, so enum order is ABI-relevant to table indexing.
- `struct cgen_fields`: holds raw fields such as generic bit slices (`f_8_8`, `f_16_4`, etc.), typed register selectors (`f_src16_rn`, `f_dst32_rn_unprefixed_HI`), immediates (`f_imm_8_s4`, `f_imm3_S`), displacements (`f_dsp_*`), bit-addressing fields, labels, and conditions.
- `CGEN_INIT_PARSE/INSERT/EXTRACT/PRINT`: currently empty macros, so this header does not perform default field initialization itself.

Dependencies and integration role:
- This header defines the shared schema consumed by CGEN-based opcode tables, parsers, extractors, inserters, printers, assemblers, and disassemblers for the M32C target.
- The `extern "C"` guard at the end shows it is meant to be includable from both C and C++ code.
- The field names imply tight coupling to instruction-description tables and encode/decode routines elsewhere; this file provides identifiers and storage layout, not behavior.

Risks:
- Enum ordering is fragile: changing or inserting members changes numeric IDs and therefore any table indexed by `CGEN_INSN_TYPE`.
- The huge generated identifier set is difficult to audit manually; addressing-mode mistakes are likely to be systematic rather than isolated.
- `struct cgen_fields` uses `long` for all fields, so host-width assumptions may matter across 32-bit vs 64-bit builds.
- Empty `CGEN_INIT_*` macros mean callers must ensure zeroing/initialization elsewhere; stale field data could leak between decode/encode paths if not handled.

Study notes:
- The naming convention is the main guide to understanding the instruction space: e.g. `ADD32_L_16_16_UNPREFIXED_32_UNPREFIXED_SRC32_..._DST32_...` encodes width, format length, prefixing, source kind, and destination kind.
- The `f_dsp_*`, `f_lab_*`, and `f_cond*` fields show the target supports many displacement widths and multiple jump/condition encodings.
- This chunk only shows declarations/schema; semantics, table contents, and actual encode/decode logic are outside the visible prompt.
