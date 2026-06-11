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
