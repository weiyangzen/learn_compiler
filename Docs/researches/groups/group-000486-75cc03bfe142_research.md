## `sources/binutils-gdb/include/opcode/kvx.h`

- Purpose: master public opcode description header for KVX assembler/disassembler support in binutils. It defines the operand/relocation/codeword schema, then exposes architecture-specific tables for `kv3_v1`, `kv3_v2`, and `kv4_v1`.
- Important symbols:
  - Global shape limits: `KVXMAXSYLLABLES`, `KVXMAXOPERANDS`, `KVXMAXBUNDLEISSUE`, `KVXMAXBUNDLEWORDS`, `KVXNUMCORES`, `KVXNUMBUNDLINGS`.
  - Encoding model: `kvx_reloc`, `kvx_bitfield`, `kvx_operand`, `kvx_codeword`, `kvxopc`, `kvx_core_info`.
  - Pseudo-reloc/pseudo-function support: `kvx_pseudo_relocs`, `pseudo_func`, `enum kvx_rel`.
  - Operand/opcode flags: `kvxSIGNED`, `kvxCANEXTEND`, `kvxBITMASK`, `kvxWRAPPED`, and `kvxOPCODE_FLAG_*`.
- Dependencies and configuration:
  - Relocation plumbing depends on `bfd_reloc_code_real_type`, so this header is tied to BFD/binutils relocation infrastructure.
  - Uses flexible array members (`relocs[]`, `bfield[]`), implying companion `.c` data objects must allocate these precisely.
  - Forward-declares `struct symbol`; pseudo functions are assembler-facing, not standalone ISA metadata.
- Integration role:
  - `kvx_core_info` binds opcode tables, resource tables, reservation tables, pseudo functions, register files, and ELF core IDs into a per-core descriptor.
  - Massive `Method_kvx_*_enum` enumerations appear to provide stable IDs for immediates, modifiers, register classes, separators, and every instruction mnemonic; these likely index parser/decoder tables elsewhere.
  - `Bundling_*`, `Resource_*`, and `Reservation_*` constants model VLIW issue/bundling constraints for scheduling/validation, not just raw decode.
- Risks:
  - This looks generated or generator-maintained; the enormous synchronized enums/extern tables make manual edits error-prone.
  - Repeated `KVX_REGFILE_*` macro blocks appear verbatim three times; harmless under identical definitions, but a maintenance hazard if one copy diverges.
  - `bundling_*_names()` helpers are `static` in a header, so every includer gets a copy; acceptable but easy to duplicate debug-only logic across TUs.
  - ABI/tooling correctness depends on enum/table order staying aligned with external arrays such as `kvx_*_optab`, modifier tables, register tables, and reservation tables.
- Study notes: read this as a schema plus exported datasets, not executable logic. The key mental model is “instruction tables + relocation descriptors + bundling/resource constraints + per-core selection.”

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

## `sources/binutils-gdb/include/opcode/m68hc11.h`

- Purpose: central opcode/operand/register-flag header for Motorola 68HC11, 68HC12, and XGATE support. It serves both ISA description and MCU register-map documentation.
- Important symbols:
  - CCR/config/register bit definitions such as `M6811_S_BIT`, `M6811_TDRE`, `M6811_ADPU`, etc.
  - Memory-mapped I/O offsets `M6811_PORTA` through `M6811_CONFIG`, documenting the 68HC11 peripheral block layout.
  - Operand-format flags like `M6811_OP_DIRECT`, `M6811_OP_IMM8`, `M6812_OP_IDX_*`, branch/page markers, XGATE operand markers, and CPU IDs (`cpu6811`, `cpu6812`, `cpu9s12x`, `cpuxgate`).
  - Table schemas: `struct m68hc11_opcode` and `struct m68hc12_opcode_alias`.
- Dependencies and configuration:
  - No external includes here; this is mostly pure constants and exported tables.
  - GAS-specific operand flags are explicitly not architectural encodings; they are parser/assembler classification bits layered on top of opcodes.
  - Banking constants (`M68HC12_BANK_*`) show this header also supports address translation logic for banked HC12 memory.
- Integration role:
  - `m68hc11_opcodes[]` is the canonical instruction table used across assembler/disassembler tooling, with per-op timing (`cycles_low/high`), flag effects, architecture mask, and XGATE-specific mask support.
  - Alias table `m68hc12_alias[]` lets assemblers translate unsupported HC11 mnemonics into HC12 equivalents.
  - Peripheral/register constants let debuggers, simulators, or target-specific tools refer to named device registers consistently.
- Risks:
  - Many bit masks overlap intentionally across HC11/HC12/XGATE modes; misuse outside the intended CPU mode can silently misparse instructions.
  - Operand flags are densely packed and mix addressing mode, paging, semantic markers, and internal GAS helpers in one integer, so accidental flag collisions are a maintenance risk.
  - Register map constants are documentation-grade but still tool-facing; any wrong offset would propagate into debugger/simulator behavior.
- Study notes: this file is half “MCU SFR map” and half “assembler operand taxonomy.” For instruction work, focus on `format` bits and `arch`; for device-state work, focus on the `M6811_*` register/flag block.

## `sources/binutils-gdb/include/opcode/m68k.h`

- Purpose: public opcode-table contract for classic Motorola 68k, 68881/68851, CPU32, and ColdFire families. It defines architecture masks plus the operand encoding language used by the m68k opcode tables.
- Important symbols:
  - Architecture flags: `m68000`..`m68060`, `m68881`, `m68851`, `cpu32`, `fido_a`, and ColdFire capability bits `mcfmac`, `cfloat`, `mcfisa_*`, etc.
  - Convenience masks like `m68020up`, `mfloat`, `mmmu`, and `mcf_mask`.
  - Table schemas: `struct m68k_opcode` and `struct m68k_opcode_alias`.
  - Exported datasets: `m68k_opcodes[]`, `m68k_opcode_aliases[]`, `m68k_numopcodes`, `m68k_numaliases`.
- Dependencies and configuration:
  - No code dependencies in the header itself; the main dependency is the large implicit contract encoded in the `args` string grammar described in comments.
  - The comments define two DSLs:
    - operand kinds (`D`, `A`, `#`, `*`, `~`, etc.) describing what syntactic operand is valid;
    - operand storage places (`s`, `d`, `1`, `B`, `g`, etc.) describing where bits land in instruction words.
- Integration role:
  - The opcode table is decode/encode metadata for GAS/GDB/binutils; `name`, `size`, `opcode`, `match`, `args`, and `arch` are enough to drive parser/disassembler logic elsewhere.
  - Alias tables separate canonical mnemonics from alternate names without duplicating full opcode entries.
  - The comments are effectively part of the ABI for tooling: parser/disassembler code must interpret `args` exactly as documented here.
- Risks:
  - The file is comment-heavy because the real complexity is encoded in terse `args` strings; any change to that mini-language has wide blast radius.
  - Architecture masks combine many partially overlapping CPU/FPU/MMU/ColdFire capabilities; a wrong mask can expose instructions on unsupported cores or hide legal ones.
  - Because every opcode stores up to four bytes plus variable operand data, disassembly correctness depends on consumers interpreting `size` as a pseudo-size, not the full final instruction length.
- Study notes: read this as a specification for the m68k operand DSL first, and only secondarily as a simple table declaration header.

## `sources/binutils-gdb/include/opcode/metag.h`

- Purpose: complete Meta/Meta2 opcode description header, including register-name tables, condition-code naming, instruction encoding categories, and the actual static opcode template table `metag_optab[]`.
- Important symbols:
  - Register metadata: `enum metag_unit`, `metag_reg`, and static tables `metag_regtab`, `metag_dsp_regtab`, `metag_dsp_tmpl_regtab`, `metag_acftab`.
  - Instruction taxonomy: `enum insn_encoding`, `enum insn_type`, `insn_template`.
  - Condition systems: `enum cond_code`, `enum scond_code`, `enum fcond_code`, and split-condition tables for GP/DSP/FPU forms.
  - Table-construction macros: `COND_INSN`, `FCOND_INSN`, `TEMPLATE_INSN`.
  - Bitfield helpers and masks such as `MAJOR_OPCODE`, `MINOR_OPCODE`, `IMM*` masks, `UNIT_MASK`, `DSP_REG_MASK`, etc.
- Dependencies and configuration:
  - Pure header data except for trailing function declarations (`metag_get_set_size_bytes`, etc.).
  - Uses `ATTRIBUTE_UNUSED` for one table, so includers rely on compiler support/macros supplied elsewhere in binutils headers.
  - Core feature flags (`CoreMeta11`, `CoreMeta12`, `CoreMeta21`, `FpuMeta21`, `DspMeta21`) gate entries inside a single consolidated optab.
- Integration role:
  - `metag_optab[]` is the main assembler/disassembler database: mnemonic, core flags, opcode/mask, instruction domain, encoding family, and argument-shape flags.
  - The register tables are not just names; several comments note they are ordered for longest-match parsing or encoding suitability, especially for DSP template registers.
  - Macros like `COND_INSN` expand one semantic instruction into many suffixed aliases (`EQ`, `NE`, `FEQ`, `UNE`, etc.), keeping the table dense but mechanically generated.
- Risks:
  - The file explicitly warns that `metag_optab[]` ordering is critical. Reordering entries can change decode preference or alias resolution.
  - Large static tables live in the header, so every translation unit including it gets a private copy; acceptable for generated metadata, but costly and easy to misuse.
  - Condition-expansion macros generate many near-duplicate entries; small macro mistakes can introduce broad mnemonic/encoding mismatches.
  - DSP template register tables depend on subtle load/store indexing and longest-string matching; manual edits are especially fragile.
- Study notes: this is more than a declaration header; it is a substantial portion of the target description itself. For understanding behavior, start with `insn_template`, then the condition-expansion macros, then inspect how `metag_optab[]` groups GP, FPU, DSP, and DSP-FPU instructions.
