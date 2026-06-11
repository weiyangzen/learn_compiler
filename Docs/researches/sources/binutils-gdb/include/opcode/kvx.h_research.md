# Research: sources/binutils-gdb/include/opcode/kvx.h

Source group: `group-000486-75cc03bfe142`
Grouped report: `Docs/researches/groups/group-000486-75cc03bfe142_research.md`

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
