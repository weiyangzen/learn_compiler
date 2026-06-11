# Research: sources/binutils-gdb/opcodes/kvx-opc.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/opcodes/kvx-opc.c`
Chunk count: 13

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/kvx-opc.c/chunk-6e39b80296da-00001-of-00013_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/kvx-opc.c/chunk-6e39b80296da-00002-of-00013_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/kvx-opc.c/chunk-6e39b80296da-00003-of-00013_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/kvx-opc.c/chunk-6e39b80296da-00004-of-00013_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/kvx-opc.c/chunk-6e39b80296da-00005-of-00013_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/kvx-opc.c/chunk-6e39b80296da-00006-of-00013_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/kvx-opc.c/chunk-6e39b80296da-00007-of-00013_research.md` |
| 8 | 1835008-2097152 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/kvx-opc.c/chunk-6e39b80296da-00008-of-00013_research.md` |
| 9 | 2097152-2359296 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/kvx-opc.c/chunk-6e39b80296da-00009-of-00013_research.md` |
| 10 | 2359296-2621440 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/kvx-opc.c/chunk-6e39b80296da-00010-of-00013_research.md` |
| 11 | 2621440-2883584 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/kvx-opc.c/chunk-6e39b80296da-00011-of-00013_research.md` |
| 12 | 2883584-3145728 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/kvx-opc.c/chunk-6e39b80296da-00012-of-00013_research.md` |
| 13 | 3145728-3383873 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/kvx-opc.c/chunk-6e39b80296da-00013-of-00013_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-6e39b80296da-00001-of-00013`

## `sources/binutils-gdb/opcodes/kvx-opc.c`

Partial-view note: this chunk is a large static metadata block for the KVX `kv3_v1` ISA inside GNU `opcodes`; the visible code is table-driven, not algorithmic.

**Purpose**
- Defines assembler/disassembler-facing ISA data for KVX `kv3_v1`: register namespaces, aliases, decode lookup tables, operand encodings, relocation recipes, textual modifiers, and scheduler/resource reservation tables.
- Acts as the glue layer between symbolic KVX syntax and binary encoding details consumed by binutils components.

**Important symbols and configuration**
- `kvx_kv3_v1_regfiles[]`: register-file boundaries and decode offsets for GPR/PGR/QGR/SFR and vector/block/tile/matrix/coproc-style groups. This is the top-level register namespace layout.
- `kvx_kv3_v1_registers[]`: canonical register dictionary plus many aliases and packed/sub-lane names.
  - Examples visible here: scalar aliases like `$sp`, `$tp`, `$fp`, `$rp`; system regs like `$pc`, `$ps`; vector/system families like `$vsfr*`; grouped array regs like `$a0..a63`, `$a0_lo`, `$a0.x`, `$a0a1`, `$a0a1a2a3`.
- `kvx_kv3_v1_dec_registers[]`: reverse/decode map from logical register numbers to entries in `kvx_kv3_v1_registers[]`; essential for disassembly choosing a printable name.
- Modifier string tables such as `mod_kv3_v1_scalarcond`, `mod_kv3_v1_comparison`, `mod_kv3_v1_rounding`, `mod_kv3_v1_variant`, aggregated by `kvx_kv3_v1_modifiers[]`.
- `kvx_kv3_v1_pseudo_func[]`: pseudo-relocation functions exposed to assembly syntax, including `signed32`, `gotoff`, `got`, `gotaddr`, `pcrel`, and TLS forms (`tlsgd`, `tlsle`, `tlsld`, `dtpoff`, `tlsie`), often with separate 32/43/64-bit encodings and mode gates like `PSEUDO_32_ONLY` / `PSEUDO_64_ONLY`.
- `struct kvx_reloc ...`: relocation descriptors mapping logical immediates to ELF relocation sequences like `R_KVX_S43_PCREL_EX6 + UP27 + LO10`. These capture absolute, PC-relative, GOT-relative, TP-relative, and TLS cases.
- `struct kvx_operand ...`: operand schemas defining type, width, signedness/wrapping, accepted relocations, allowed register masks, and bitfield placement.
  - Immediate examples: `kv3_v1_signed16_opnd`, `kv3_v1_upper27_lower10_opnd`, `kv3_v1_extend6_upper27_lower10_opnd`.
  - Register-class examples: `kv3_v1_registera_opnd`, `kv3_v1_registerm_opnd`, `kv3_v1_systems3_opnd`.
  - Modifier examples: `kv3_v1_rounding_opnd`, `kv3_v1_scalarcond_opnd`, `kv3_v1_variant_opnd`.
- Resource/scheduling data:
  - `kvx_kv3_v1_resource_names[]`, `kvx_kv3_v1_resources[]`.
  - Reservation tables like `Reservation_kv3_v1_ALU_FULL_table`, `..._LSU_AUXR_AUXW_table`, `..._BCU_table`; these encode per-cycle unit usage for issue/resource modeling.

**Dependencies**
- `elf/kvx.h`: visible source of relocation enum names like `R_KVX_*`.
- `opcode/kvx.h`: likely defines `struct kvx_Register`, `struct kvx_operand`, operand type enums, register class enums, relocation helper structs, and `kvxSIGNED`/`kvxWRAPPED`.
- `bfd.h` and `libbfd.h`: BFD relocation identifiers such as `BFD_RELOC_KVX_*` used by pseudo-relocation descriptors.
- Standard headers are incidental here; the real dependency surface is ELF/BFD/opcode KVX ABI definitions.

**Integration role**
- Assembler side: pseudo functions and operand descriptors tell GAS/opcodes how to parse immediates, register classes, modifiers, and relocation-bearing expressions.
- Disassembler side: register/decode tables and modifier strings provide human-readable names and suffixes.
- Linker/ELF ABI side: `kvx_reloc` and pseudo relocation entries bridge textual operands to concrete `R_KVX_*` relocation records.
- Scheduler/model side: reservation tables provide machine resource accounting for instruction issue classes.

**Risks**
- High synchronization risk: these tables must stay consistent with `elf/kvx.h`, `opcode/kvx.h`, and any assembler/parser logic. A single off-by-one in register indexes or bitfield positions would silently corrupt encoding/decoding.
- Alias density is very high. Multiple printable names for one underlying register make canonicalization and round-trip disassembly fragile.
- Relocation definitions are split across BFD reloc IDs and ELF reloc enums; mismatches can break linking or emit wrong fixups.
- Many register-class operands are encoded as dense bitmask arrays. These are hard to audit manually and easy to regress if generated data changes.
- Reservation tables are data-heavy and repetitive; scheduler/resource regressions are likely to be subtle and architecture-specific.

**Study notes**
- Read this as generated ISA metadata, not hand-written business logic.
- The core mental model is:
  1. register file ranges define namespaces,
  2. register tables define names/aliases,
  3. operand tables define encoding layout and admissible values,
  4. reloc tables define how symbolic immediates become ELF fixups,
  5. reservation tables define execution-resource costs.
- The operand naming convention is informative:
  - `upper27_lower10`, `extend6_upper27_lower10` describe split immediate layouts.
  - suffixes like `_0/_1/_2/_3`, `E/O`, `M4` indicate constrained register subclasses or alignment/lane restrictions.
- Because this is only a partial chunk, no conclusions should be drawn yet about instruction opcode rows or any code that consumes these tables.

### Chunk 2: `chunk-6e39b80296da-00002-of-00013`

## `sources/binutils-gdb/opcodes/kvx-opc.c`

This chunk is the KV3 v1 opcode-description data for binutils/GDB’s KVX target. It finishes the KV3 v1 reservation/resource tables, publishes `kvx_kv3_v1_core_info`, and then defines a large slice of `kvx_kv3_v1_optab[]`, the assembler/disassembler opcode table for ALU, LSU, BCU, TCA, and MAU instructions.

Important symbols and configuration visible here:
- `Reservation_kv3_v1_*_table[]`: per-instruction resource-usage matrices keyed by `kvx_kv3_v1_RESOURCE_MAX`, with resource columns such as `ISSUE`, `TINY`, `LITE`, `FULL`, `LSU`, `MAU`, `BCU`, `TCA`, `AUXR`, `AUXW`, `CRRP`, `CRWL`, `CRWH`, `NOP`.
- `kvx_kv3_v1_reservation_table_table[]`: indexed indirection from reservation enum to the concrete table.
- `kvx_kv3_v1_core_info`: binds the opcode table, core name `"kv3-1"`, resources, ELF core id, pseudo-op hook, reservation tables, and resource names into one target descriptor.
- `kvx_kv3_v1_optab[]`: each `struct kvxopc` entry defines mnemonic (`.as_op`), encoding words (`.opcode`, `.mask`, `.flags`), instruction length (`.wordcount`, `.coding_size`), bundling/reservation class, operand descriptors (`.format`), and assembly print form (`.fmtstring`).

Encoding/dependency patterns:
- Multiword encodings are systematic:
  - simple = 1 word / 32 bits
  - double = 2 words / 64 bits, usually adds `kvxOPCODE_FLAG_IMMX0`
  - triple = 3 words / 96 bits, usually adds `IMMX0` + `IMMX1`
- Functional-unit flags on extension words track the pipeline domain: `kvxOPCODE_FLAG_ALU`, `LSU`, or `MAU`.
- Operand decoding depends heavily on external operand descriptor objects such as `kv3_v1_registerw_opnd`, `kv3_v1_signed10_opnd`, `kv3_v1_upper27_lower10_opnd`, `kv3_v1_extend27_upper27_lower10_opnd`, `kv3_v1_splat32_opnd`, condition operands, and special-register classes.
- Bundling and reservation variants (`*_X`, `*_Y`) mirror longer encodings and seem to model wider issue/resource consumption.

Integration role:
- This is table-driven ISA definition data used by assembler/disassembler logic rather than executable algorithms.
- The visible instruction families span:
  - integer/vector ALU ops (`abs*`, `add*`, `and*`, `eor*`, `avg*`, `comp*`, `cmove*`)
  - branch/control (`call`, `cb`, `await`, `barrier`, `errop`)
  - LSU/atomic/cache ops (`acswap*`, `aladd*`, `alclr*`, `d1inval`, `dinvall`, `dtouchl`, `dzerol`, `fence`)
  - BCU alignment/copy ops (`aligno`, `alignv`, `xcopyo`, `xmovefo`)
  - MAU/floating-point/DSP ops (`cmul*`, `dot2*`, `crc*`, `fadd*`, `fcomp*`, `fdot2*`)
  - TCA conversion ops (`convdhv*`, `convwbv*`)
- `fmtstring` plus `.format` are the user-facing assembly contract; `.opcode`/`.mask` plus flags are the binary contract.

Risks and maintenance concerns:
- The data is highly repetitive and likely generated; manual edits are error-prone, especially when keeping opcode/mask, operand order, bundling class, and reservation class aligned.
- Small mismatches between `simple/double/triple` variants could silently break immediate extension handling or scheduling metadata.
- Reservation-table correctness matters beyond assembly syntax: wrong `AUXR/AUXW/CR*` usage or wrong bundling class could affect hazard/scheduler modeling.
- Because this is only a chunk, instruction coverage and enum definitions are incomplete here; any study should verify the surrounding enum/order contracts before changing table indices.

Study notes:
- Read `kvx_kv3_v1_core_info` as the top-level anchor, then trace one instruction family across its simple/double/triple entries to understand the generator pattern.
- The operand naming convention is informative: `signed10`, `upper27_lower10`, `extend27_*`, `offset27`, `pcrel17/27`, `byteshift`, `rounding`, `silent`, etc. encode both syntax and bit-layout strategy.
- A good verification tactic is to compare one mnemonic family across units, for example `addd/addw`, `acswapd/acswapw`, `faddd/faddw`, or `dot2*`, since they expose the consistent schema used throughout this file.

### Chunk 3: `chunk-6e39b80296da-00003-of-00013`

## `sources/binutils-gdb/opcodes/kvx-opc.c`

This chunk is a dense opcode-definition table for KVX `kv3_v1` instructions. It does not show executable logic; instead it enumerates instruction encodings used by binutils opcode consumers. The visible portion is dominated by floating-point/MAU ops (`ffma*`, `ffms*`, `fmul*`, `fsbf*`, `fixed*`, `float*`), load/store forms (`lbs`, `lbz`, `ld`, `lhs`, `lhz`, `lq`, `lws`, `lwz`, `lo`), integer/logical ops (`ior*`, `land*`, `lnand*`, `lior*`, `lni*`, `insf`, `make`, `maxd`), and a few control/system/cache ops (`get`, `goto`, `icall`, `igoto`, `loopdo`, `i1inval*`).

Important symbols and configuration visible here:
- Each entry is a struct-like descriptor with `.as_op`, `.codewords`, `.wordcount`, `.coding_size`, `.bundling`, `.format`, `.rclass`, and `.fmtstring`.
- `.codewords` pairs raw opcode values with masks and mode/resource flags such as `kvxOPCODE_FLAG_MODE64`, `kvxOPCODE_FLAG_MODE32`, `kvxOPCODE_FLAG_IMMX0`, `kvxOPCODE_FLAG_IMMX1`, and unit tags like `..._MAU`, `..._LSU`, `..._ALU`.
- Operand decoding is delegated through referenced operand descriptors like `kv3_v1_registerw_opnd`, `kv3_v1_registerz_opnd`, `kv3_v1_signed10_opnd`, `kv3_v1_upper27_lower10_opnd`, `kv3_v1_extend27_upper27_lower10_opnd`, `kv3_v1_rounding_opnd`, `kv3_v1_silent_opnd`, `kv3_v1_variant_opnd`, and `kv3_v1_lsucond_opnd`.
- Multiword immediate encodings follow a strong pattern: `simple` = 32-bit single word, `double` = 64-bit with `IMMX0`, `triple` = 96-bit with `IMMX0` + `IMMX1`.
- `.bundling` couples the opcode to execution resources/reservations, e.g. `Bundling_kv3_v1_MAU`, `..._LSU`, `..._LITE`, `..._TINY`, `..._BCU`, plus `_X`/`_Y` variants for extended encodings.

Dependencies and integration role:
- This table clearly depends on operand-definition symbols and bundling/reservation enums declared elsewhere in the KVX opcode backend.
- The structure is suited for assembler/disassembler/decoder generation: `as_op` provides mnemonic spelling, `format` provides operand interpretation, `fmtstring` provides assembly pretty-printing, and opcode/mask pairs provide matching/encoding metadata.
- Resource annotations imply downstream scheduling or bundle-validation logic also consumes this table, not just parsing/disassembly.

Risks and maintenance concerns:
- The table is highly repetitive, so copy/paste or generator bugs would be hard to spot: wrong mask, wrong bundling class, or wrong operand descriptor could silently misencode an instruction family.
- Variant families must stay internally consistent across `simple`/`double`/`triple` and register/immediate forms; this chunk shows many near-identical rows where one wrong flag or operand helper would break only a narrow form.
- Dotted mnemonics like `fmulwc.c`, `fsbfdc.c`, `fsbfwc.c` indicate spelling-sensitive aliases; assembler parsing must match these strings exactly.
- Because this is only a chunk, the surrounding array/type definition and any generation provenance are not visible, so validation strategy cannot be confirmed from the prompt alone.

Study notes:
- Read families horizontally: the same mnemonic usually appears as register-register, immediate-small, extended-immediate, and rounded/silent variants.
- The operand helper names encode bit-layout intent; `upper27_lower10`, `extend27_*`, `offset27`, `pcrel27`, `splat32`, and `stopbit*` are the quickest way to understand encoding differences.
- Bundling names map roughly to hardware units: `MAU` for multiply/FP-style ops, `LSU` for loads/cache ops, `ALU`/`LITE`/`TINY` for scalar logic, `BCU` for branch/control, `TCA` for tensor/array-style ops.

### Chunk 4: `chunk-6e39b80296da-00004-of-00013`

## `sources/binutils-gdb/opcodes/kvx-opc.c`

This chunk is a dense, data-only slice of the KV3 v1 opcode descriptor table. It enumerates instruction forms for arithmetic/logic (`max*`, `min*`, `nand*`, `neor*`, `nior*`), multiply/accumulate and media-style ops (`mul*`, `mma*`, `msbf*`, `sbfx*`, `sbmm*`), shifts/rotates (`sll*`, `sra*`, `srl*`, `rol*`, `ror*`), control/system ops (`nop`, `ret`, `rfe`, `sleep`, `stop`, `tlb*`, `waitit`, `syncgroup`, `scall`), PC-relative formation (`pcrel`), and LSU store/load-family encodings (`sb`, `sh`, `sw`, `sd`, `so`, `sq`, `xlo`). The role is clearly declarative: each record describes one concrete assembly spelling plus one encoding form.

Important symbols and structure visible here:
- `.as_op` is the mnemonic string.
- `.codewords[]` holds one to three instruction words, each with `.opcode`, `.mask`, and `.flags`.
- `.wordcount` and `.coding_size` distinguish 32/64/96-bit encodings.
- `.flags` combine ISA-mode gating (`kvxOPCODE_FLAG_MODE64|kvxOPCODE_FLAG_MODE32`) with extension/functional-unit tags such as `IMMX0`, `IMMX1`, `ALU`, `MAU`, and `LSU`.
- `.bundling` pairs a bundling class with a reservation class, e.g. `Bundling_kv3_v1_TINY`, `..._MAU_X`, `..._LSU_Y`; this ties opcode definitions to packetization/scheduling constraints, not just bit encodings.
- `.format[]` points to operand descriptor objects like `kv3_v1_registerw_opnd`, `kv3_v1_signed10_opnd`, `kv3_v1_upper27_lower10_opnd`, `kv3_v1_extend27_upper27_lower10_opnd`, `kv3_v1_splat32_opnd`, and system-register operand classes.
- `.fmtstring` defines operand rendering, showing this table likely serves both assembly parsing and disassembly printing.

Dependencies visible from the chunk are all table-driven metadata providers: operand descriptor symbols, bundling/reservation enums, and opcode-flag constants. Immediate-extension handling depends on paired/triple word forms with `IMMX0`/`IMMX1`, especially for long immediates (`w064`, `s037`, `s054`, extended offsets). Several mnemonics appear multiple times with the same base opcode family but different operand decoders, such as `rswap`, `set`, `wfxl`, and `wfxm`; that implies downstream code must resolve variants by operand typing, not mnemonic alone.

Integration and study notes:
- The chunk shows the core pattern of this file: one semantic instruction often expands into several encoding variants (`simple`, `double`, `triple`, splat/immediate/register forms).
- LSU entries encode addressing mode directly in operand descriptors and format strings: plain offset, conditional store, scaled addressing, and extended-offset multiword forms.
- System/control instructions are encoded as zero-operand or single-operand table entries with tight masks, likely matching privileged ISA behavior elsewhere.

Risks in this slice are mostly maintenance and correctness risks from repetition:
- High duplication makes mask/opcode drift easy across sibling variants.
- Multiword immediate forms rely on exact pairing of main opcode bits, `IMMX*` flags, and operand extractors; any mismatch would silently misencode/disassemble.
- Reused opcode patterns with different operand classes can create ambiguity if parser/disassembler ordering is wrong.
- Bundling/reservation metadata is security/perf relevant for assemblers and simulators; a wrong class would not change syntax but could break packet legality or scheduling analysis.

Study this file as a generated ISA schema rather than hand-written logic: compare sibling entries within one mnemonic family first, then trace how operand descriptor names map to bitfield layouts and how bundling classes partition ALU/MAU/LSU/system instructions.

### Chunk 5: `chunk-6e39b80296da-00005-of-00013`

## `sources/binutils-gdb/opcodes/kvx-opc.c`

This chunk is a table-driven ISA description for KVX, spanning the tail of the `kv3_v1` opcode list and the start of the `kv3_v2` machine description. It is data, not algorithmic control flow: assembler/disassembler behavior is encoded through large static tables of instruction forms, registers, modifiers, relocations, and operand layouts.

**Purpose**
- The `kv3_v1` portion enumerates concrete instruction encodings for mnemonics such as `xlo`, `xso`, `xmma484*`, `lnor*`, `lor*`, `ord`, `ornd`, `xor*`, with single/double/triple-word forms for larger immediates.
- The `kv3_v2` portion defines the architectural namespace needed by the parser/encoder:
  - register file ranges: `kvx_kv3_v2_regfiles`
  - printable register names and aliases: `kvx_kv3_v2_registers`
  - decode lookup from logical register number to table index: `kvx_kv3_v2_dec_registers`
  - textual modifier suffixes: `mod_kv3_v2_*` and `kvx_kv3_v2_modifiers`
  - pseudo-relocation functions: `kvx_kv3_v2_pseudo_func`
  - relocation composition descriptors: `kv3_v2_*_reloc`
  - operand bitfield/reloc/register-class descriptors: `kv3_v2_*_opnd`

**Important symbols and configuration**
- Instruction descriptors use a consistent schema:
  - `.as_op`: mnemonic text
  - `.codewords[]`: opcode/mask pairs plus per-word flags like `kvxOPCODE_FLAG_IMMX0`, `kvxOPCODE_FLAG_IMMX1`, `kvxOPCODE_FLAG_LSU`, `kvxOPCODE_FLAG_ALU`
  - `.wordcount` and `.coding_size`: instruction length in 32-bit words / bits
  - `.bundling`: execution-slot and reservation metadata such as `Bundling_kv3_v1_LSU_X` or `Reservation_kv3_v1_ALU_TINY_Y`
  - `.format`: ordered operand descriptors, e.g. `&kv3_v1_upper27_lower10_opnd`
  - `.fmtstring`: assembly pretty-printer template
- The `xlo`/`xso` families show the immediate-extension pattern clearly:
  - 32-bit form uses compact immediates like `signed10`
  - 64-bit form splits into `upper27_lower10`
  - 96-bit form adds extension words via `extend27_upper27_lower10` or `extend27_offset27`
- `kvx_kv3_v2_registers` exposes extensive aliasing:
  - scalar GPR aliases like `$sp`, `$tp`, `$fp`, `$rp`
  - packed/vector aliases such as `$r0r1.lo`, `$r0r1r2r3.x`
  - large special/system register banks (`$s*`, `$vsfr*`)
  - matrix/tile/buffer/coproc register namespaces (`$a*`, grouped `a0..a63`, lane aliases `.x/.y/.z/.t`, `.lo/.hi`)
- `kvx_kv3_v2_pseudo_func` maps assembler pseudo-functions like `pcrel`, `got`, `gotoff`, `tls*`, `gotaddr` onto concrete relocation recipes, often with multiple width/mode variants (`PSEUDO_32_ONLY`, `PSEUDO_64_ONLY`, `PSEUDO_ALL`).
- Operand descriptors encode ABI-relevant bit placement:
  - bit widths and signedness/wrapping via `.width`, `.flags`
  - exact instruction bit slices in `.bfield`
  - allowable relocations in `.relocs`
  - legal register subsets through bitmap arrays such as `kv3_v2_registera_0_opnd_regs`

**Dependencies and integration role**
- This file depends on externally defined enums/macros/types like `kvxOPCODE_FLAG_*`, `Bundling_*`, `Reservation_*`, `BFD_RELOC_KVX_*`, `R_KVX_*`, `struct kvx_operand`, `struct kvx_reloc`, `struct pseudo_func`, and many predeclared operand/reloctable symbols.
- It is tightly integrated with GNU binutils/BFD:
  - BFD relocation constants are embedded directly in pseudo-reloc and reloc descriptors.
  - Assembler encoding, disassembler printing, and probably GAS expression lowering all consume the same tables.
- The visible operand definitions suggest code generation or templated emission rather than hand-written source: the naming is systematic, repetitive, and machine-like.

**Risks**
- Correctness is extremely table-sensitive: a wrong mask, shift, bundling class, or register bitmap silently changes encoding/decoding semantics.
- The dense alias tables mean off-by-one errors can misname registers without obvious compile-time failure.
- Pseudo-reloc variants with the same `.name` but different mode/bit-size rely on selection logic elsewhere; mismatches there would produce wrong relocation choice.
- The `fmtstring`/`.format` pairing must stay aligned; any operand order drift will break printed assembly or parser expectations.
- Because immediate encodings are split across words (`LO10/UP27/EX6/EX27`), ABI/toolchain interoperability depends on these descriptors exactly matching linker relocation semantics.

**Study notes**
- Read this as a declarative schema, not executable logic.
- Track one mnemonic family at a time; `xlo` and `xso` are good examples for understanding how 32/64/96-bit KVX encodings scale.
- For `kv3_v2`, the key conceptual layers are:
  1. register namespaces and aliases
  2. modifier suffix vocabularies
  3. relocation recipes
  4. operand bitfield layouts
- The repeated `_0/_1/_2/_3` register operand variants appear to enforce lane/alignment/subclass constraints through bitmap filters plus `bias`/`shift`, which is important for vector/matrix/tile operand legality.

### Chunk 6: `chunk-6e39b80296da-00006-of-00013`

`sources/binutils-gdb/opcodes/kvx-opc.c` in this chunk is a data-heavy KV3 v2 opcode-description block for binutils/gdb. It defines operand metadata, resource/bundling tables, and a large slice of the `kvx_kv3_v2_optab[]` instruction table used by assembler/disassembler and likely scheduler-aware tooling for the KVX backend.

**Purpose**
- Encodes how KV3 v2 operands are parsed/encoded via `struct kvx_operand`: register classes, immediates, modifiers, relocations, and bit placement.
- Publishes core scheduling metadata via `kvx_kv3_v2_resource_names`, `kvx_kv3_v2_resources`, reservation tables, and `kvx_kv3_v2_core_info`.
- Defines many concrete instruction forms in `kvx_kv3_v2_optab[]`, including simple/double/triple encodings for ALU and LSU operations.

**Important visible symbols and configuration**
- Operand descriptors:
  - Register operands like `kv3_v2_registerw_opnd`, `kv3_v2_registerz_opnd`, `kv3_v2_registerm_opnd`, `kv3_v2_registern_opnd`, `kv3_v2_registerq_opnd`, `kv3_v2_registero_opnd`, `kv3_v2_registert_opnd`.
  - Class-specific split variants such as `_0`, `_1`, `_2`, `_3` use `shift` and `bias` plus boolean `regs[]` masks to constrain aligned sub-register selections.
  - System-register families like `kv3_v2_systemalone_opnd`, `kv3_v2_systemra_opnd`, `kv3_v2_systems2_opnd`, `kv3_v2_systems3_opnd`, `kv3_v2_systems4_opnd`, `kv3_v2_systemt2_opnd`, `kv3_v2_systemt3_opnd`, `kv3_v2_systemt4_opnd` use large 512-entry masks to whitelist legal register numbers.
- Modifier/immediate operands:
  - Modifiers: `kv3_v2_rounding_opnd`, `kv3_v2_scalarcond_opnd`, `kv3_v2_schannel_opnd`, `kv3_v2_shufflev_opnd`, `kv3_v2_shufflex_opnd`, `kv3_v2_silent_opnd`, `kv3_v2_simdcond_opnd`, `kv3_v2_splat32_opnd`, `kv3_v2_variant_opnd`.
  - Immediates: `kv3_v2_signed10_opnd`, `kv3_v2_signed16_opnd`, `kv3_v2_unsigned6_opnd`, `kv3_v2_upper27_lower10_opnd`, `kv3_v2_upper27_lower5_opnd`, `kv3_v2_stopbit2_stopbit4_opnd`, `kv3_v2_sysnumber_opnd`.
  - Reloc-capable immediates include signed16 and signed37/wrapped32 forms, with relocation arrays referencing symbols like `kv3_v2_pcrel_signed16_reloc`, `kv3_v2_signed37_reloc`, `kv3_v2_tls*_*_reloc`.
- Resource/scheduling data:
  - Resource names: `ISSUE`, `TINY`, `LITE`, `FULL`, `LSU`, `MAU`, `BCU`, `TCA`, `AUXR`, `AUXW`, `CRRP`, `CRWL`, `CRWH`, `NOP`.
  - Capacity vector `kvx_kv3_v2_resources` gives issue width / functional-unit counts.
  - Reservation tables are single-cycle (`kvx_kv3_v2_RESERVATION_TABLE_LINES == 1`) and encode per-instruction resource consumption for many bundling classes such as `Reservation_kv3_v2_ALU_TINY_X_table`, `Reservation_kv3_v2_LSU_AUXR_AUXW_Y_table`, `Reservation_kv3_v2_BCU_TINY_TINY_MAU_XNOP_table`.
  - `kvx_kv3_v2_core_info` ties optable, core id string `"kv3-2"`, ELF core id, pseudo-funcs, reservation tables, and resource metadata together.
- Opcode table:
  - `kvx_kv3_v2_optab[]` entries are highly regular: mnemonic `as_op`, one or more `codewords`, `wordcount`, `coding_size`, bundling/reservation ids, operand `format`, and printer `fmtstring`.
  - Visible families include unary ALU ops (`abs*`, `neg*`, `not*`, `sx*`, `zx*`), arithmetic/bitwise ops (`add*`, `and*`), vector-lane scaled ops (`addx2*`, `addx4*`, `addx8*`, `addx16*`, `addx32*`, `addx64*`), and atomic/coherent LSU ops (`acswap*`, `aladd*`, `alclr*`, `ald`, `alw`, `asd`, `asw`).
  - Encoding forms distinguish:
    - `simple`: single 32-bit word.
    - `double`: 64-bit with one extension word, often `kvxOPCODE_FLAG_IMMX0`.
    - `triple`: 96-bit with `IMMX0` + `IMMX1`.
  - Operand patterns visibly reuse immediate-extender operands like `kv3_v2_upper27_lower10_opnd`, `kv3_v2_upper27_lower5_opnd`, `kv3_v2_extend27_upper27_lower10_opnd`, `kv3_v2_offset27_opnd`, `kv3_v2_extend27_offset27_opnd`.

**Dependencies and integration role**
- This chunk depends on earlier declarations not shown here:
  - types/enums such as `RegClass_kv3_v2_*`, `Immediate_kv3_v2_*`, `Modifier_kv3_v2_*`, `Bundling_kv3_v2_*`, `Reservation_kv3_v2_*`, `kvxOPCODE_FLAG_*`.
  - relocation symbols and helper tables like `kv3_v2_pseudo_func`, `kv3_v2_boolcas_opnd`, `kv3_v2_coherency_opnd`, `kv3_v2_offset27_opnd`.
- The file is clearly a central backend description source: assembler encoding, disassembler decoding, relocation handling, and issue/bundling validation all consume these tables.

**Risks / audit points**
- Heavy repetition suggests generated code; if the generator or source spec is wrong, errors propagate widely and are hard to spot manually.
- Operand correctness depends on consistent `width`, `shift`, `bias`, `reg_nb`, and `bfield` layout. The system-register operands are worth auditing because some visible entries have small `.width` values but 9-bit encoded fields and `reg_nb = 512`, which may be intentional but is non-obvious.
- Split-register variants (`_0`..`_3`) rely on mask arrays plus bias math; off-by-one or alignment mistakes would silently misencode legal register subsets.
- Immediate-extension forms reuse the same mnemonic across simple/double/triple encodings; decoder precedence and mask specificity must be exact to avoid ambiguous matches.
- Bundling/resource ids are embedded per opcode entry. A mismatch between opcode semantics and reservation table choice would affect scheduler/hazard modeling rather than basic encode/decode, making regressions harder to catch.

**Study notes**
- Read this file as a declarative ISA database, not handwritten logic.
- A useful pattern: start from one mnemonic family (`addd`, `andd`, `acswapd`) and compare its `simple`/`double`/`triple` forms to understand how immediates and address extensions are represented.
- For register classes, the `_0/_1/_2/_3` variants show how packed paired/quad/matrix/tile registers are restricted by alignment.
- For backend behavior, `format[]` plus `fmtstring` explains assembly syntax, while `codewords[]` plus operand `bfield` explains binary layout, and reservation tables explain issue-slot/resource usage.

### Chunk 7: `chunk-6e39b80296da-00007-of-00013`

## `sources/binutils-gdb/opcodes/kvx-opc.c`

- **Purpose:** This chunk is a large run of KV3 v2 opcode descriptor initializers. Each entry binds an assembly mnemonic (`.as_op`) to one or more machine-word encodings (`.codewords`), operand schemas (`.format`), execution/bundling metadata, and the printed assembly syntax (`.fmtstring`).

- **Important symbols/configuration:** The repeated fields are the key API of this table:
  - `.codewords[{ opcode, mask, flags }]` defines decode/encode matching. Multiword forms add extension words flagged with `kvxOPCODE_FLAG_IMMX0` / `kvxOPCODE_FLAG_IMMX1`.
  - `.wordcount` and `.coding_size` distinguish 32-bit `simple`, 64-bit `double`, and 96-bit `triple` forms.
  - `.bundling` uses `Bundling_kv3_v2_*` and `Reservation_kv3_v2_*` classes to tag issue-slot / resource usage, with families like `TINY`, `LITE`, `FULL`, `MAU`, `LSU`, `BCU`, `ALL`, plus `_X` / `_Y` extended forms.
  - `.format` references many operand descriptor objects such as `kv3_v2_registerw_opnd`, `kv3_v2_upper27_lower10_opnd`, `kv3_v2_splat32_opnd`, `kv3_v2_pcrel27_opnd`, `kv3_v2_rounding_opnd`, `kv3_v2_variant_opnd`, `kv3_v2_lsucond_opnd`, etc.
  - `.fmtstring` is the visible assembly contract and must stay aligned with `.format`; examples include plain binary ops (`" %s = %s, %s"`), predicated moves (`"%s %s? %s = %s"`), control flow (`" %s"`), and memory addressing (`"%s%s %s = %s[%s]"`).

- **Instruction coverage visible here:** The chunk spans several major families:
  - Integer/vector ALU and compare/select: `avg*`, `cmove*`, `comp*`, `eor*`, `ior*`, `land*`, `lnand*`, `lnior*`.
  - Control/system: `await`, `barrier`, `break`, `call`, `cb`, `goto`, `loopdo`, `icall`, `igoto`, `get`, `iget`.
  - Bit/field ops: `clrf`, `clz*`, `ctz*`, `extfs`, `extfz`, `insf`, `cbs*`, `cls*`.
  - Cache / coherence / fence ops: `d1inval`, `dflush*`, `dinval*`, `dpurge*`, `dtouch*`, `i1inval*`, `fence`.
  - Loads and memory forms: `lbs/lbz/ld/lhs/lhz/lq/lws/lwz/lo`, each with many immediate, scaled, conditional, and extended-offset variants.
  - Multiply/accumulate and FP/MAU ops: `cmul*`, `crc*`, `dot2*`, `madd*`, `fadd*`, `fcomp*`, `ffma*`, `ffms*`, `fmul*`, `fsbf*`, `fix*`, `float*`, `fnarrow*`, `frec*`, `fsdiv*`, `fsrec*`, etc.

- **Dependencies:** This chunk depends directly on:
  - operand descriptor objects (`kv3_v2_*_opnd`);
  - flag constants (`kvxOPCODE_FLAG_MODE64`, `MODE32`, `IMMX0`, `IMMX1`, `ALU`, `LSU`, `MAU`);
  - bundling/reservation enums (`Bundling_kv3_v2_*`, `Reservation_kv3_v2_*`).
  These are the glue between textual assembly, binary encoding, and issue/resource modeling.

- **Integration role:** This is opcode-table data for the opcodes layer. It is likely consumed by assembler/disassembler logic to:
  - choose the correct encoding variant from operand shape;
  - decode machine words back into mnemonic + operand text;
  - enforce execution-unit / bundling constraints through reservation metadata.

- **Risks:** This chunk is extremely repetition-heavy, so the main failure mode is silent table corruption:
  - wrong `mask` or `opcode` causing decode aliasing;
  - wrong operand descriptor ordering causing mis-encoded immediates or registers;
  - mismatched `fmtstring` versus `.format`, especially for predicated and suffix-bearing forms;
  - incorrect `_X`/`_Y` bundling or `IMMX0`/`IMMX1` flags on extended-immediate forms;
  - copy/paste drift across dense load/store variant matrices and FP instruction families.

- **Study notes:** The autogenerated comment names are useful shorthand:
  - `simple` = single 32-bit word.
  - `double` = 64-bit form with one extension word.
  - `triple` = 96-bit form with two extension words.
  - suffixes like `s010`, `s037`, `w032`, `w064` track immediate/extension style.
  - `splat32` forms add a broadcast-style operand marker in `.format`.
  - The visible naming scheme makes it practical to compare families side by side; for example, most `*_registerW_registerZ_registerY_simple` entries have a parallel immediate-bearing `*_double` or `*_triple` form with the same mnemonic.

### Chunk 8: `chunk-6e39b80296da-00008-of-00013`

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

### Chunk 9: `chunk-6e39b80296da-00009-of-00013`

## `sources/binutils-gdb/opcodes/kvx-opc.c`

This chunk is table-driven ISA metadata, not executable logic. It finishes a large `kv3_v2` opcode descriptor array and then starts `kv4_v1` register-file/register-name tables used by the KVX opcode backend. The visible code is clearly intended for assembler/disassembler-style encode/decode, where instruction selection, formatting, and register naming are controlled by static data.

**Purpose**
- The opcode entries describe many `kv3_v2` instructions, especially:
  - LSU/store forms such as `so`, `sq`, `sw`, `xso`, `xlo`
  - ALU/shift/bitwise forms such as `srabos`, `srad`, `sraw`, `srl*`, `srs*`, `ord`, `orw`, `xorw`, `nord`, `nxord`
  - vector/TCA/BCU-style ops such as `xcopy*`, `xmma*`, `xmove*`, `xsplat*`, `xsendrecvo`
  - system/control ops such as `stop`, `syncgroup`, `waitit`, `tlbread`, `tlbwrite`, `wfxl`, `wfxm`
- The `kvx_kv4_v1_regfiles[]`, `kvx_kv4_v1_registers[]`, and `kvx_kv4_v1_dec_registers[]` arrays define register-space layout and name aliases for a newer architecture/version (`kv4_v1`).

**Important symbols and configuration**
- Opcode records use fields like:
  - `.as_op`: mnemonic
  - `.codewords`: opcode/mask/flag tuples for 32/64/96-bit encodings
  - `.wordcount`, `.coding_size`: instruction width
  - `.bundling`: execution-slot / reservation metadata
  - `.format`: ordered operand-descriptor pointers such as `&kv3_v2_registerw_opnd`, `&kv3_v2_signed10_opnd`, `&kv3_v2_extend27_offset27_opnd`
  - `.fmtstring`: assembly pretty-printer template
- Encoding variants are systematic:
  - `simple` = 1 word / 32-bit
  - `double` = 2 words / 64-bit
  - `triple` = 3 words / 96-bit
  - extended immediates are carried by extra codewords flagged with `kvxOPCODE_FLAG_IMMX0` / `IMMX1`
- Mode gating is present almost everywhere with `kvxOPCODE_FLAG_MODE64|kvxOPCODE_FLAG_MODE32`.
- Functional-unit routing is explicit through bundling/reservation enums like `Bundling_kv3_v2_LSU`, `..._TINY`, `..._TCA`, `..._BCU`, `..._MAU`.
- `kvx_kv4_v1_regfiles[]` partitions the logical register namespace into ranges such as GPR, PGR, QGR, SFR, X16R, X2R, X32R, X4R, X64R, XBR, XCR, XMR, XTR, XVR.
- `kvx_kv4_v1_registers[]` stores `{ decoded_value, "name" }` pairs and includes many aliases:
  - scalar GPRs: `$r0`…`$r63`
  - paired/quad aliases: `$r0r1`, `$r0r1r2r3`, `.lo/.hi/.x/.y/.z/.t`
  - special registers: `$pc`, `$ps`, `$sp`, `$tp`, `$fp`, `$rp`, many `$sN`, `$vsfrN`
  - vector/aggregate `a*` register families and packed aliases
- `kvx_kv4_v1_dec_registers[]` is a reverse lookup from decode ordinal to an index into `kvx_kv4_v1_registers[]`.

**Dependencies**
- Visible dependencies are all symbolic/table-based:
  - operand descriptors like `kv3_v2_*_opnd`
  - flag constants like `kvxOPCODE_FLAG_MODE64`, `..._ALU`, `..._LSU`
  - bundling/reservation enums
  - `struct kvx_Register`
- Those definitions are not shown here, so this chunk depends on surrounding file/header declarations to interpret operands, hazard classes, and architectural register classes.

**Integration role**
- This is core backend metadata for GNU `opcodes` support of KVX.
- The opcode table likely feeds instruction matching, encoding, and disassembly formatting.
- The register tables likely feed register parsing, alias resolution, and printed register names across assembler/disassembler paths.
- The version split is visible in the chunk itself: `kv3_v2` opcode data is adjacent to `kv4_v1` register metadata, so one source file appears to centralize multi-version architectural description.

**Risks**
- The file is highly repetitive and likely generated; manual edits would be error-prone.
- Many mnemonics have multiple width/operand variants sharing the same `.as_op`; correctness depends on exact mask specificity and table ordering.
- Aliased registers are extremely dense. A single off-by-one in `kvx_kv4_v1_registers[]` or `kvx_kv4_v1_dec_registers[]` would silently misname registers during decode.
- Some opcode comments start with `~_Opcode-...`; the meaning of that marker is not visible here, so changing or filtering entries without broader context would be risky.
- The chunk ends mid-array, so any reasoning about full `kv4_v1` decode coverage must remain provisional.

**Study notes**
- Read this as declarative ISA data, not handwritten logic.
- For opcodes, the useful pattern is: mnemonic -> operand descriptor list -> codeword width -> bundling class.
- For registers, track three layers separately:
  - register-file range metadata
  - printable register aliases
  - decode-index indirection
- The chunk suggests a backend that models both encoding length and pipeline/resource constraints directly in opcode metadata, which is important if later code performs bundle legality or hazard-aware assembly/disassembly.

### Chunk 10: `chunk-6e39b80296da-00010-of-00013`

## `sources/binutils-gdb/opcodes/kvx-opc.c`

This chunk is the table-driven definition layer for the KVX `kv4_v1` opcode set. It maps textual modifiers, pseudo-relocation helpers, operand encodings, register-class legality masks, resource reservation models, and the start of the actual instruction opcode table (`kvx_kv4_v1_optab`). Integration-wise, this is the data backbone an assembler/disassembler/scheduler would consume to parse mnemonics, choose encodings, apply relocations, and validate bundle/resource constraints for `kv4-1`.

Important symbols and configuration visible here:
- Modifier string tables such as `mod_kv4_v1_scalarcond`, `mod_kv4_v1_rounding`, `mod_kv4_v1_variant`, collected in `kvx_kv4_v1_modifiers[]`. These define suffix spellings like `.eqz`, `.rn`, `.us`, `.l1`.
- `kvx_kv4_v1_pseudo_func[]` defines assembler pseudo-functions for relocation-aware operands: `signed32`, `gotoff`, `got`, `tlsgd`, `tlsle`, `tlsld`, `dtpoff`, `tlsie`, `gotaddr`, `pcrel`, `pcrel16`. Multiple entries share the same `.name` but differ by `avail_modes`, `bitsize`, and relocation composition, so lookup must be overload-aware rather than name-unique.
- `struct kvx_reloc` instances such as `kv4_v1_pcrel_signed43_reloc`, `kv4_v1_gotaddr_signed64_reloc`, `kv4_v1_tlsle_signed37_reloc` encode how a logical immediate is split across ELF relocation records (`R_KVX_*`) and whether it is absolute, PC-relative, GOT-relative, TP-relative, or base-relative.
- `struct kvx_operand` definitions tie operand kinds to encoding layout: width, shift, signed/wrapped flags, allowed relocations, and physical bitfield placement. Examples:
  - immediates split across fragments: `kv4_v1_upper27_lower10_opnd`, `kv4_v1_extend6_upper27_lower10_opnd`, `kv4_v1_extend27_upper27_lower10_opnd`
  - modifier operands: `kv4_v1_boolcas_opnd`, `kv4_v1_coherency_opnd`, `kv4_v1_rounding_opnd`
  - register classes with legality masks: `kv4_v1_registerw_opnd`, `kv4_v1_registerm_opnd`, `kv4_v1_systems3_opnd`
- Large `*_regs[]` bitmaps constrain which logical register numbers are valid for each register class/alignment variant (`vectorReg_0..3`, `pairedReg_0..1`, `quadReg_0..3`, system-only subsets such as `onlyraReg`, `onlygetReg`, `onlysetReg`, `onlyswapReg`, `onlyfxReg`).
- Scheduling/bundling metadata is defined by `kvx_kv4_v1_resource_names`, `kvx_kv4_v1_resources`, many `Reservation_kv4_v1_*_table` arrays, `kvx_kv4_v1_reservation_table_table[]`, and `kvx_kv4_v1_core_info`. The reservation rows model per-cycle usage of units like `ISSUE`, `TINY`, `LITE`, `FULL`, `LSU`, `MAU`, `BCU`, `AUXR`, `AUXW`, and control-register ports.
- The start of `kvx_kv4_v1_optab[]` shows how individual instructions are described:
  - each mnemonic entry carries one or more `codewords` with opcode/mask/flags
  - `wordcount` and `coding_size` distinguish 32/64/96-bit forms
  - `bundling` links opcode forms to execution-class and reservation-table entries
  - `format` references the operand descriptors above
  - `fmtstring` defines assembly syntax
  - examples shown include unary arithmetic (`abs*`, `neg*`, `not*`, sign/zero-extend), binary arithmetic (`add*`, `abd*`), and atomic swaps (`acswap*`) with short, double-word, and triple-word encodings.

Dependencies visible from names only: this data depends on KVX-specific enums/macros/types such as `BFD_RELOC_KVX_*`, `R_KVX_*`, `ELF_KVX_CORE_KV4_1`, `kvxOPCODE_FLAG_*`, `Bundling_kv4_v1_*`, `Reservation_kv4_v1_*`, `Modifier_*`, `Immediate_*`, `RegClass_*`, `struct kvx_reloc`, `struct kvx_operand`, `struct kvxopc`, and `struct kvx_core_info`. This chunk does not show the consuming code, but the data layout clearly assumes external logic that indexes modifier arrays, selects pseudo-reloc variants, and interprets bitfield splits exactly.

Risks and study notes:
- This is highly order-sensitive data. Array ordering in `kvx_kv4_v1_modifiers[]`, reservation table lookup arrays, and repeated pseudo-function overloads must match enum values and consumer expectations exactly.
- Bitfield packing is the main correctness hazard. Split immediates like `upper27/lower10`, `upper27/lower5`, and extended 64-bit forms combine multiple instruction words and relocation pieces; a single width/shift/offset mismatch would silently misencode symbols.
- The register legality masks are dense and repetitive; edits are hard to review and easy to desynchronize from `bias`, `shift`, and `reg_nb`.
- Several mnemonics have many encoding variants under one spelling (`addd`, `acswapd`, `gotoff`, `pcrel`), so assembler selection logic likely depends on operand type, mode, and relocation fit rather than mnemonic alone.
- The shown opcode entries demonstrate a useful reading pattern: start from `format` operands, then match `fmtstring`, then inspect `codewords` and `bundling` to understand both syntax and pipeline cost. Since this is only a chunk, the full opcode table and enum definitions are not visible here.

### Chunk 11: `chunk-6e39b80296da-00011-of-00013`

## `sources/binutils-gdb/opcodes/kvx-opc.c`

This chunk is a dense slice of KVX opcode metadata: repeated table entries describe how individual mnemonics are encoded, decoded, printed, and resource-classified. The visible entries cover many families: integer add/addx variants, atomic LSU ops (`aladd*`, `alclr*`, `ald/alw`, `asd/asw`), bitwise/logical ops (`and*`, `eor*`), comparisons/conditional moves, cache-control ops (`dflush*`, `dinval*`, `dpurge*`, `dtouch*`), dot-product/CRC instructions, and a large floating-point/MAU block (`fadd*`, `ffma*`, `fmul*`, `fcomp*`, conversions).

Important symbols and configuration are the per-opcode fields:
- `.as_op`: assembler mnemonic, sometimes with suffixes like `.c`.
- `.codewords`: one or more machine words with `.opcode`, `.mask`, and `.flags`.
- `.wordcount` / `.coding_size`: distinguish 32-bit simple, 64-bit double, and 96-bit triple encodings.
- `.bundling`: execution-slot and reservation metadata, e.g. `Bundling_kv4_v1_TINY`, `LSU`, `MAU`, `BCU`, plus matching `Reservation_*`.
- `.format`: ordered operand descriptors such as `kv4_v1_registerw_opnd`, `kv4_v1_upper27_lower5_opnd`, `kv4_v1_pcrel27_opnd`, `kv4_v1_rounding_opnd`, `kv4_v1_silent_opnd`.
- `.fmtstring`: textual assembly rendering template.

Dependencies visible in the chunk are entirely table-driven: these entries rely on operand descriptor objects, opcode flag constants (`kvxOPCODE_FLAG_MODE64`, `MODE32`, `IMMX0`, `IMMX1`, `ALU`, `LSU`, `MAU`), and bundling/reservation enums defined elsewhere. The integration role is central for assembler/disassembler behavior and likely also instruction legality/scheduler validation: a consumer can match bits against `.mask`, select the right variant, decode operands through `.format`, and print through `.fmtstring`.

Main risks in this slice are table-maintenance risks rather than algorithmic ones:
- Heavy repetition makes mask/opcode copy-paste mistakes plausible.
- Simple/double/triple variants must stay aligned on mnemonic, operand order, and immediate-extension semantics.
- Bundling/reservation mismatches could create backend scheduling bugs even when encoding is correct.
- Similar opcode families (`addw` vs `addx*w`, `comp*` vs `fcomp*`, signed vs unsigned, splat vs non-splat) are easy to confuse.
- Multiword immediate encodings (`upper27_lower5`, `upper27_lower10`, `extend27_*`) are especially error-prone.

Study notes:
- The chunk shows a clear naming convention: suffixes like `simple`, `double`, `triple` mirror encoding width; operand-type suffixes encode the form.
- Immediate-bearing variants often add `IMMX0`/`IMMX1` flag words and switch bundling from base classes to `_X` / `_Y`.
- Resource class shifts are meaningful: ALU/TINY or LITE for scalar ops, LSU for memory/cache/atomic ops, MAU for multiply/floating-point, BCU for branches.
- Floating-point entries encode extra modifiers through operand descriptors rather than separate mnemonics: `rounding`, `silent`, `conjugate`, `multransm_multransl`, etc.
- This is a generated-looking declarative ISA database; if researching behavior, group by operand pattern and execution class rather than by mnemonic alone.

### Chunk 12: `chunk-6e39b80296da-00012-of-00013`

## `sources/binutils-gdb/opcodes/kvx-opc.c`

This chunk is a dense, table-driven slice of KVX `kv4_v1` opcode metadata. It defines assembler/disassembler entries for many instruction families rather than executable logic: floating-point arithmetic/conversion (`fmul*`, `fnarrow*`, `fneg*`, `fsbf*`, `fsdiv*`, `fwiden*`), control/system ops (`get`, `goto`, `icall`, `igoto`, `ret`, `rfe`, `loopdo`, `rswap`), cache/invalidation ops, scalar/vector-ish integer logic (`iord*`, `ior*`, `nand*`, `neor*`, `max*`, `min*`, `sbf*`), load instructions (`lbs/lbz/ld/lhs/lhz/lws/lwz/lo/lq`), and MAU multiply / multiply-accumulate families (`madd*`, `mul*`, `msbf*`, `mm212w`/`mma212w`/`mms212w`). The visible structure strongly suggests this file is the authoritative encoding table consumed by opcode parsing/printing code elsewhere.

Important symbols are the per-entry descriptor fields: `.as_op` is the mnemonic; `.codewords[]` carries raw opcode words, masks, and mode/extension flags; `.wordcount` and `.coding_size` distinguish 32/64/96-bit encodings; `.bundling` records execution-slot/resource classing such as `Bundling_kv4_v1_TINY`, `...LITE`, `...FULL`, `...MAU`, `...LSU`, `...BCU`; `.format[]` references operand descriptor objects like `kv4_v1_registerw_opnd`, `kv4_v1_signed10_opnd`, `kv4_v1_upper27_lower10_opnd`, `kv4_v1_variant_opnd`, `kv4_v1_lsucond_opnd`; `.fmtstring` defines assembly syntax rendering. Dependencies visible in this chunk are entirely on those operand-descriptor globals plus flag/enum constants such as `kvxOPCODE_FLAG_MODE64`, `MODE32`, `IMMX0`, `IMMX1`, `ALU`, `LSU`, and `MAU`. Multiword immediate encodings are a recurring pattern: “simple” entries use inline immediates/registers, “double” and “triple” entries extend the immediate through extra `IMMX*` codewords using operand combinators like `upper27_lower10`, `extend27_upper27_lower10`, `extend6_upper27_lower10`, and `upper27_lower5` with optional `splat32`.

Integration-wise, this chunk is doing more than mnemonic lookup: it encodes functional-unit scheduling constraints and likely legality checks for instruction bundling. The load families also show how one mnemonic expands into many addressing forms: scaled register indexing, conditional loads (`lsucond`/`lsomask`), short signed offsets, and extended offsets via extra words. Similar overloading exists for logical/arithmetic mnemonics (`max*`, `min*`, `nand*`, `ior*`, `sbf*`) across register, short-immediate, and extended-immediate forms. Main risks in this kind of table are descriptor-order ambiguity for repeated mnemonics, mask overlap between related encodings, mismatches between operand splitter descriptors and actual bit layouts, and incorrect bundling/reservation annotations causing downstream scheduling or validation bugs. Study notes: read these entries as families rather than one-offs; compare one mnemonic across `simple`/`double`/`triple` variants, then compare across unit classes (`TINY` vs `LITE` vs `FULL` vs `MAU` vs `LSU` vs `BCU`) to understand both encoding shape and pipeline placement.

### Chunk 13: `chunk-6e39b80296da-00013-of-00013`

## `sources/binutils-gdb/opcodes/kvx-opc.c`

This chunk is the tail of a generated/data-driven opcode description table for KVX, dominated by `kv4_v1` instruction forms plus the file’s final cross-version lookup tables. Each entry describes one assembler-visible variant: mnemonic (`.as_op`), binary encoding (`.codewords[].opcode/.mask/.flags`), instruction length (`.wordcount`, `.coding_size`), execution-slot metadata (`.bundling`, reservation), operand schema (`.format`), and assembly pretty-print template (`.fmtstring`). The visible range covers many `s*`, `x*`, load/store, shuffle, system, TLB, and vector/TCA forms, then terminates the opcode array with a sentinel and a comment noting `1230` instructions.

Important symbols/configuration visible here:
- Per-variant operand descriptors such as `kv4_v1_registerw_opnd`, `kv4_v1_signed10_opnd`, `kv4_v1_upper27_lower5_opnd`, `kv4_v1_extend27_offset27_opnd`, `kv4_v1_splat32_opnd`, `kv4_v1_qindex_opnd`.
- Encoding flags like `kvxOPCODE_FLAG_MODE64`, `kvxOPCODE_FLAG_MODE32`, `kvxOPCODE_FLAG_IMMX0`, `kvxOPCODE_FLAG_IMMX1`, `kvxOPCODE_FLAG_ALU`, `kvxOPCODE_FLAG_LSU`; these distinguish ISA mode support and multiword immediate extension behavior.
- Bundling/resource classes such as `Bundling_kv4_v1_TINY`, `_LITE`, `_LSU`, `_TCA`, `_MAU`, with matching `Reservation_*` values. These look essential for packetization/scheduler legality, not just syntax.
- Final exported dispatch tables:
  - `kvx_core_info_table[] = { &kvx_kv3_v1_core_info, &kvx_kv3_v2_core_info, &kvx_kv4_v1_core_info }`
  - `kvx_registers_table[]`
  - `kvx_modifiers_table[]`
  - `kvx_regfiles_table[]`
  These unify per-core metadata behind indexed arrays, implying upstream code selects a core/version and then dereferences the matching tables.

Dependencies and integration role:
- This file depends on many externally defined operand descriptors, register arrays, modifier arrays, regfile arrays, and core-info structs for KV3/KV4 variants.
- The opcode records are likely consumed by binutils opcode/assembler/disassembler code to parse operands, match mnemonics, encode immediates, decode machine words, and enforce bundle/resource constraints.
- Multiword variants (`double`, `triple`) show the integration between primary opcode words and immediate-extension words via `IMMX0/IMMX1`, with format descriptors like `upper27_lower10` or `extend27_upper27_lower10` stitching the value back together.
- Repeated mnemonics with distinct operand forms (`sb`, `sd`, `sh`, `sw`, `xlo`, `scall`, `set`, `wfxl`, `wfxm`) indicate overload resolution is table-driven by masks and operand descriptors rather than handwritten logic.

Risks:
- The table is extremely repetitive; correctness depends on every opcode/mask/format/bundling tuple being perfectly aligned. Small generator or edit mistakes would silently misencode or misdecode instructions.
- Many mnemonics have overlapping families of 32/64/96-bit encodings and register/immediate forms; ambiguity resolution depends on masks and operand schemas being non-conflicting.
- LSU forms (`sb/sd/sh/sw/so/sq/xso/xlo`) mix condition/mask bits, scaled addressing, and multiple immediate widths; extension-word flag mistakes would likely break relocation/encoding paths.
- Some late entries are marked with `~_Opcode...` comments, which suggests aliases, compatibility forms, or generated metadata variants; if toolchain consumers assume uniqueness by mnemonic, these may be subtle edge cases.

Study notes:
- Read this as declarative ISA metadata, not executable logic. The key pattern is: mnemonic + encoding words + operand schema + scheduling class.
- The `xlo` family is a good representative of complexity: scalar/vector destinations, masking, qindex/pack variants, and 1/2/3-word offset encodings all share one mnemonic family.
- The final four global tables are the main non-`kv4_v1` content in this chunk and are important because they expose how the rest of binutils selects architecture-specific opcode/register metadata across `kv3_v1`, `kv3_v2`, and `kv4_v1`.
