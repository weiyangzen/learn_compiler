## Partial file: `sources/binutils-gdb/gas/config/tc-aarch64.c`

This chunk is the AArch64 GAS target backend’s mid/lower layer: it finalizes fragments, resolves immediate-only fixups, encodes many relocation forms, initializes target lookup tables, and parses AArch64-specific CLI/directive state. It sits between generic GAS machinery (`fragS`, `fixS`, DWARF CFI, BFD relocations, symbol tables) and AArch64-specific opcode/feature metadata.

**Purpose and integration role**
- Alignment/frag handling: `md_estimate_size_before_relax`, `md_section_align`, `aarch64_handle_align`, and `aarch64_init_frag` adapt generic GAS fragment emission to AArch64 instruction alignment and ELF mapping-symbol rules.
- Debug/unwind integration: `tc_aarch64_frame_initial_instructions`, `tc_aarch64_regname_to_dw2regnum`, and `aarch64_dwarf2_addr_size` bridge AArch64 register/address conventions into DWARF2 CFI/unwind encoding.
- Fixup/relocation pipeline: `md_pcrel_from_section`, `fix_insn`, `fix_mov_imm_insn`, `try_to_encode_as_unscaled_ldst`, `md_apply_fix`, `tc_gen_reloc`, `cons_fix_new_aarch64`, and `aarch64_fix_adjustable` form the core assembly-time encoding and relocation handoff path.
- Target init/config: `md_begin`, `aarch64_after_parse_args`, `md_parse_option`, `.cpu/.arch/.arch_extension` parsers, and large CPU/arch/feature tables establish ABI, endian, CPU feature sets, hash tables, and object format selection.
- ELF/COFF finalization: `elf64_aarch64_target_format`, `coff_aarch64_target_format`, `aarch64_cleanup`, `check_mapping_symbols`, and `aarch64_adjust_symtab` handle late object-format cleanup.

**Important symbols and configuration**
- ABI/object-format state:
  - `aarch64_abi`, with defaults chosen in `aarch64_after_parse_args`.
  - `ilp32_p`, `llp64_p`, `target_big_endian`, `use_big_obj`.
  - ELF SFrame helpers: `aarch64_support_sframe_p`, `aarch64_sframe_get_abi_arch`, and ELF-only CFA register globals set in `md_begin`.
- Instruction/fixup machinery:
  - `fixS::tc_fix_data.inst` carries deferred `aarch64_inst` state into `fix_insn`.
  - `AARCH64_OPND_*` drives operand-specific post-parse encoding.
  - `BFD_RELOC_AARCH64_*` switch arms in `md_apply_fix` distinguish locally encodable fixups from ones that must survive to the object file.
  - `AARCH64_PCREL_OFFSET` centralizes PC-relative base adjustment.
- Parser/lookup tables:
  - Hash tables like `aarch64_ops_hsh`, `aarch64_reg_hsh`, `aarch64_cond_hsh`, `aarch64_shift_hsh`, plus system-register/hint/barrier tables.
  - Static option tables: `aarch64_opts`, `aarch64_long_opts`, `aarch64_cpus`, `aarch64_archs`, `aarch64_features`, `aarch64_dependencies`, `aarch64_abis`.

**Key behaviors**
- `aarch64_handle_align` emits zero bytes up to instruction-word alignment, then repeats the 4-byte little-endian AArch64 NOP (`d503201f`), matching executable alignment semantics.
- `try_to_encode_as_unscaled_ldst` is a user-friendly fallback: if a scaled LDR/STR immediate cannot encode, the assembler attempts LDUR/STUR-style unscaled encoding when legal.
- `fix_mov_imm_insn` enforces MOV alias selection rules: prefer MOVZ, then MOVN, then ORR, with SP/ZR restrictions respected.
- `fix_insn` handles non-linker fixups for immediate-bearing aliases and addressing forms; `md_apply_fix` handles the broader relocation universe, including TLS/TLSDESC and MOVW group relocations.
- `tc_gen_reloc` converts GAS fixups into BFD reloc entries and adjusts addends differently for RELA vs REL.
- Feature parsing is dependency-aware:
  - `aarch64_feature_enable_set` and `aarch64_feature_disable_set` compute transitive dependency closures.
  - `aarch64_update_virtual_dependencies` derives virtual/composite features.
  - `aarch64_parse_features` enforces “add extensions before remove extensions” ordering and has special-case SME/SVE/SVE2 compatibility handling.

**Dependencies visible in this chunk**
- Generic GAS/BFD infrastructure: `fragS`, `fixS`, `segT`, `asection`, `arelent`, `bfd_set_arch_mach`, `bfd_reloc_type_lookup`, `symbol_*`, `fix_new_exp`, `as_bad_where`, `notes_alloc`.
- AArch64 opcode metadata/helpers: `aarch64_opcode_table`, `aarch64_get_opcode`, `aarch64_replace_opcode`, `aarch64_opcode_encode`, operand index helpers, immediate encoders like `encode_addsub_imm`, `encode_movw_imm`, `encode_branch_ofs_26`, etc.
- ELF mapping-symbol and SFrame helpers: `mapping_state_2`, `insert_data_mapping_symbol`, `elf_adjust_symtab`, `SFRAME_*`.
- Static architecture metadata arrays: system registers, barrier/hint options, condition codes, register names, CPU/arch/feature tables.

**Risks and edge cases**
- Fixup correctness is highly table-driven; subtle operand/opcode mismatches can surface as late `gas_assert`s rather than graceful diagnostics.
- The MOVW/TLS relocation handling mixes local encoding with forced linker-visible relocations; REL vs RELA behavior is easy to break.
- Feature parsing has intentional special cases around SME/SVE/SVE2; future ISA additions could interact badly if dependency tables are incomplete.
- `get_upper_str` allocates per inserted uppercase alias and this chunk shows no freeing path; likely acceptable for assembler lifetime, but worth noting as init-time heap growth.
- `aarch64_handle_align` assumes instruction stream is always little-endian for NOP bytes, which is correct for AArch64 instruction encoding but non-obvious beside big-endian target support.

**Study notes**
- Read this chunk alongside earlier parsing/codegen parts of `tc-aarch64.c`; many helpers referenced here (`parse_reg`, `aarch64_force_relocation`, opcode encoders) are defined elsewhere in the same file or adjacent AArch64 opcode sources.
- The biggest conceptual seams are:
  - parse-time instruction representation vs fixup-time re-encoding,
  - local fixup resolution vs emitted relocation preservation,
  - ISA/CPU feature selection vs instruction admission/error reporting.
- For debugging assembler behavior, start from `md_apply_fix` for relocation/immediate issues and from `md_begin` plus `aarch64_parse_features` for option/feature-gating issues.
