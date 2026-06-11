# Research: sources/binutils-gdb/opcodes/csky-opc.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/opcodes/csky-opc.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/csky-opc.h/chunk-295d6978ba1a-00001-of-00002_research.md` |
| 2 | 262144-332417 | `Docs/researches/chunks/sources/binutils-gdb/opcodes/csky-opc.h/chunk-295d6978ba1a-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-295d6978ba1a-00001-of-00002`

## `sources/binutils-gdb/opcodes/csky-opc.h` (chunk 1/2)

- **Purpose:** This header is the C-SKY opcode database and operand/schema layer for GNU `opcodes`/assembler support. It defines operand kinds, register metadata, encoding macros, relocation/relaxation flags, and large `csky_v1_opcodes` / `csky_v2_opcodes` tables that map mnemonics to 16-bit and 32-bit instruction layouts.

- **Important symbols/configuration:** `enum operand_type` is the core taxonomy for register classes, immediates, offsets, lists, bracketed memory forms, FPU/VDSP operands, and pseudo/dummy operands used for aliases or compressed forms. `struct operand`, `struct soperand`, `union csky_operand`, `struct csky_opcode_info`, and `struct csky_opcode` model encoded operands plus per-mnemonic metadata: ISA flags, relocation needs, relaxation, control-transfer classification, and optional special worker callbacks. `OP_TABLE_NUM`, `MAX_OPRND_NUM`, the `OPRND_MASK_*` / `OPRND_SHIFT_*` constants, and the `OPCODE_INFO*`, `SOPCODE_INFO*`, `OP16`/`OP32`/`DOP*` macro family form a table-construction DSL. `BUILD_AS` changes whether `work` function pointers are preserved or nulled, so the same table can serve assembler and non-assembler consumers differently.

- **Dependencies:** The file includes `opcode/csky.h` for architecture/ISA constants such as `CSKYV1_ISA_E1`, `CSKY_ARCH_*`, relocation enums, and helper macros like `IS_CSKY_ARCH_V1`. It includes `safe-ctype.h` for `ISDIGIT`/`ISALNUM`. Worker callbacks such as `v1_work_lrw`, `v2_work_addi`, `float_work_fmovi`, and comments referencing `gas/config/tc-csky.c` show direct integration with GAS encoding, literal-pool placement, relocation emission, and relax/fixup logic.

- **Register/ABI layer:** `struct csky_reg_def` plus the V1/V2 general/control register tables encode textual names, ABI aliases, bank numbers, architecture support masks, and optional feature strings. `get_register_name`, `get_register_number`, and the `csky_get_*` wrappers are the visible name-resolution/parsing API for assemblers/disassemblers. `cskyv1_psr_bits` and `cskyv2_psr_bits` provide symbolic PSR bit parsing, including trust-extension-specific `sie`.

- **Integration role:** The opcode tables are the binary-tooling ground truth for instruction selection and pretty-printing. They cover base integer ISA, control-transfer, relocatable literal loads (`lrw`, `movih`, `ori`), DSP, FPU, cache/TLB ops, trust/security instructions, Java-related ops, enhanced DSP, and VDSP vector instructions. The use of dummy/duplicate operands (`DUMMY_REG`, `2IN1_DUMMY`, `DUP_*`) shows this file also models assembler aliases and compressed-vs-wide encoding selection rather than just raw decode schemas.

- **Risks / maintenance notes:** The header is highly macro-driven and data-heavy, so small mask/shift mistakes are hard to audit and easy to misencode. Special operand-count sentinels (`-1` list form, `-2` “none”) are implicit protocol values. `get_register_name` uses a static buffer plus `sprintf`, so it is not reentrant/thread-safe. The file defines large data objects directly in a header; that requires strict inclusion discipline. There is at least one visible typo (`"unkown register"`), a repeated `CSKYV2_INST_BR32` define, and a duplicated `vshr.s32.r` opcode entry in this chunk, all of which are maintenance smell even if harmless at runtime.

- **Study notes:** Read this file in layers: first the operand DSL and mask conventions, then register/PSR parsing helpers, then how `_TRANSFER`, `_RELOC16/_RELOC32`, and `_RELAX` are rebound around opcode groups. For opcode-table reading, focus on patterns: alias pairs (`ld.w`/`ldw`), compressed/wide dual entries (`OP16_OP32`, `DOP16_DOP32`), and worker-backed mnemonics where encoding depends on extra assembler-side rewriting. This chunk is only a partial view and ends mid-VDSP opcode table, so table completeness cannot be judged from this excerpt alone.

### Chunk 2: `chunk-295d6978ba1a-00002-of-00002`

## `sources/binutils-gdb/opcodes/csky-opc.h`

This chunk is a dense slice of the C-SKY opcode descriptor table. It covers three visible areas: late VDSP vector instructions, a large FPU/FPUv3 instruction block, and a tail section of assembler aliases plus a few forced-32-bit encodings. The file is declarative rather than algorithmic: instruction names, raw opcode words, operand layouts, ISA feature gates, and a few per-instruction helper callbacks are encoded as table entries that the assembler/disassembler can consume.

Important symbols and configuration visible here:
- Table-entry macros: `OP32`, `OP16`, `OP16_OP32`, `OP32_WITH_WORK`, `DOP32`, `DOP32_WITH_WORK`, `OP16_OP32_WITH_WORK`.
- Operand-shape macros: `OPCODE_INFO0/1/2/3`, `SOPCODE_INFO2`, `BRACKET_OPRND`.
- Local convenience macros introduced here: `OPRND_SHIFT0` through `OPRND_SHIFT4`, which normalize `(mask, type, shift-kind)` tuples for floating-point entries.
- ISA gating constants: `CSKY_ISA_VDSP`, `CSKY_ISA_FLOAT_7E60`, `CSKYV2_ISA_E1`, `CSKYV2_ISA_1E2`, `CSKYV2_ISA_2E3`.
- Operand kinds visible in this chunk: `VREG`, `FREG`, `AREG`, `FREGLIST_DASH`, `AREG_WITH_BRACKET`, `AREG_WITH_LSHIFT_FPU`, `IMM_FLDST`, `FCONSTANT`, `HFLOAT_FMOVI`, `SFLOAT_FMOVI`, `DFLOAT_FMOVI`, `IMM9b`, `IMM4b`, `DUP_AREG`.
- Helper callbacks: `float_work_fpuv3_fstore`, `float_work_fpuv3_fmovi`, `v2_work_rotlc`, `v2_work_not`.
- Relocation override: `_RELOC32` is temporarily redefined to `BFD_RELOC_CKCORE_PCREL_FLRW_IMM8BY4` for `flrw.32`/`flrw.64`, then restored to `0`.

Dependencies and integration role:
- The chunk depends on a broader opcode-description framework defined elsewhere in the same subsystem: the entry macros, operand classifiers, ISA constants, relocation constants, and worker functions must all be provided by surrounding headers/source.
- It is ABI/tooling-relevant because these entries define accepted assembly mnemonics, aliases, operand decoding, immediate interpretation, addressing forms, and feature availability for C-SKY targets in binutils/GDB.
- The visible FPU load/store forms show tight coupling between mnemonic parsing and encoding details such as scaled immediates, register lists, bracketed addressing, and register-offset addressing.

Visible instruction families and patterns:
- VDSP vector ops: `vcmax.*`, `vcmin.*`, `vand*`, `vor*`, `vnor*`, `vxor*`, `vtst.*`, `vbperm*`, `vdch/vdcl`, `vich/vicl`, all gated by `CSKY_ISA_VDSP` and mostly using three `VREG` operands.
- Floating-point arithmetic/comparison: half (`*.16`/`*h`), single (`*.32`/`*s`), double (`*.64`/`*d`), and SIMD float (`*.f32`/`*m`) forms. Many pairs are exact aliases with the same encoding, e.g. `fadd.16`/`faddh`, `fadd.32`/`fadds`, `fadd.64`/`faddd`.
- Float conversion/move/load-store: `fftoi.*`, `fitof.*`, `fftox.*`, `fxtof.*`, `fmfvr*`, `fmtvr*`, `fld*`, `fst*`, `fldm*`, `fstm*`, `flrw*`, and immediate float moves `fmovi.{16,32,64}`.
- Alias layer at the end: semantic aliases such as `setc`, `clrc`, `rsub`, `cmplei`, `cmpls`, `cmpgt`, `tstle`, `tstne`, `rotri`/`rori`, `rotlc`, `not`, plus explicit 32-bit spellings like `xtrb0.32`, `ff0.32`, `ff1.32`.

Risks and maintenance concerns visible from the chunk:
- Alias density is high. Many mnemonics share identical encodings, so any change to matching/pretty-print priority could affect assembler ambiguity or disassembler canonicalization.
- The manual opcode table is repetition-heavy; copy/paste mistakes in opcode constants, operand masks, or ISA gates would be easy to introduce and hard to spot.
- Temporary `_RELOC32` redefinition is stateful and fragile if entries are reordered or new instructions are inserted in the wrong place.
- Store instructions frequently use `*_WITH_WORK` helpers while load forms usually do not, implying nontrivial special-case validation/rewriting for stores.
- Mixed operand-field orders in some transfer ops such as `fmfvr.64` vs `fmtvr.64` are easy to misread; they deserve careful review during debugging.

Study notes:
- Read this as data, not control flow: each entry maps mnemonic -> encoding template -> operand layout -> ISA requirement -> optional worker.
- The suffix conventions matter: `.16/.32/.64`, `h/s/d`, `.f32`, and `m` often denote the same underlying family with alternate assembler spellings.
- The `SOPCODE_INFO2 + BRACKET_OPRND` forms are the key patterns for memory operands; compare `fld/fst`, `fldr/fstr`, and `fldm/fstm` to learn immediate, register-offset, and multi-register encodings.
- The chunk ends with the sentinel `{NULL, 0, {}, {}, 0, 0, 0, 0, 0, NULL}`, confirming this is part of a static opcode table.
