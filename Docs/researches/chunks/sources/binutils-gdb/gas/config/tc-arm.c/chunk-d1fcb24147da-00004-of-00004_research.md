## `sources/binutils-gdb/gas/config/tc-arm.c` (chunk 4/4)

- **Purpose:** This chunk is the backend “finalization and policy” half of the ARM GAS target. It applies resolved fixups into instruction encodings (`md_apply_fix`), converts unresolved fixups into BFD relocations (`tc_gen_reloc`), decides when relocations must be preserved (`arm_force_relocation`, `arm_fix_adjustable`), initializes CPU/FPU/option state (`md_begin`, `md_parse_option`), emits ELF/COFF symbol/object metadata, and computes ARM EABI attributes.

- **Important symbols and logic:**
  - `md_apply_fix` is the core relocation encoder. It handles a very wide range of ARM/Thumb/T32 relocations, including:
    - ARM immediates and ADR/ADRL synthesis (`BFD_RELOC_ARM_IMMEDIATE`, `BFD_RELOC_ARM_ADRL_IMMEDIATE`)
    - ARM/Thumb load/store offsets, coprocessor offsets, MOVW/MOVT encodings
    - ARM and Thumb branches/calls, including BL/BLX interworking rewrites
    - TLS/GOT/FDPIC relocations and special ELF-only cases
    - v8.1-M branch-family relocations (`BF13`, `BF17`, `BF19`, `LOOP12`, `BFCSEL`)
  - Helper encoders/rewriters:
    - `validate_immediate_twopart`, `validate_offset_imm`
    - `negate_data_op`, `thumb32_negate_data_op`
    - `get_thumb32_insn`, `encode_thumb2_b_bl_offset`
  - Reloc emission and policy:
    - `tc_gen_reloc` maps GAS fixups to object-format relocations and rejects internal-only fixups that should have been resolved earlier.
    - `arm_force_relocation` and `arm_fix_adjustable` preserve relocations for interworking, function symbols, GOT/TLS/group relocs, and limited-range MOVW/MOVT-style relocations.
    - `arm_apply_sym_value` allows local same-section symbol folding only for specific interworking-safe branch cases.
  - Option/config state:
    - Boolean knobs include `flag_warn_syms`, `thumb_mode`, `support_interwork`, `target_big_endian`, `arm_fdpic`, `fix_v4bx`, warning modes, and float ABI selection.
    - CPU/FPU/arch selection is table-driven via `arm_cpus`, `arm_archs`, `arm_extensions`, `arm_fpus`, `arm_opts`, `arm_legacy_opts`, and `arm_long_opts`.
    - `md_begin` builds opcode/register/condition/reloc hash tables and merges selected CPU/FPU feature sets.
  - ELF attribute generation:
    - `aeabi_set_public_attributes` derives `Tag_CPU_arch`, profile, ISA use, VFP/NEON/MVE/divide/virtualization tags from selected or autodetected feature sets.
    - `get_aeabi_cpu_arch_from_fset` and `have_ext_for_needed_feat_p` implement the architecture-to-EABI mapping logic.

- **Dependencies visible in this chunk:**
  - Heavy dependence on GAS/BFD internals: `fixS`, `fragS`, `segT`, `arelent`, `asymbol`, `bfd_reloc_code_real_type`, `bfd_set_arch_mach`, `bfd_reloc_type_lookup`.
  - ARM feature machinery and symbol metadata macros: `ARM_CPU_HAS_FEATURE`, `ARM_MERGE_FEATURE_SETS`, `THUMB_IS_FUNC`, `ARM_IS_FUNC`, `S_FORCE_RELOC`, `S_GET_SEGMENT`, `S_SET_THREAD_LOCAL`, `BSF_FUNCTION`.
  - Object-format conditionals are pervasive: `OBJ_ELF`, `OBJ_COFF`, `TE_PE`, `TE_WINCE`, `TE_VXWORKS`.
  - Byte encoding helpers (`md_chars_to_number`, `md_number_to_chars`, `put_thumb32_insn`) connect fixup logic to actual instruction bytes.

- **Integration role in the assembler:**
  - This code sits between earlier parsing/instruction selection and final object emission.
  - Parser/directive state (`.cpu`, `.arch`, `.fpu`, `.arch_extension`, CLI `-mcpu/-march/-mfpu/...`) feeds `selected_arch`, `selected_ext`, `selected_cpu`, `selected_fpu`, which are then consulted by fixup and relocation logic.
  - At output time it:
    - patches instruction bytes for resolvable fixups,
    - emits relocations for unresolved or linker-required cases,
    - annotates symbols for ARM/Thumb interworking,
    - chooses output target format and ARM EABI attributes.

- **Risks and maintenance notes:**
  - `md_apply_fix` is a large switch with many architecture- and object-format-specific paths; regressions are likely if new relocations or ISA variants are added without updating range checks, REL/RELA handling, and interworking rewrites together.
  - Interworking behavior is encoded through symbol attributes plus same-section/local-symbol heuristics; mistakes here can silently produce wrong `bl`/`blx` transformations or incorrect relocation suppression.
  - CPU/arch/extension tables are duplicated across parsing and EABI-attribute selection (`arm_cpus`, `arm_archs`, `cpu_arch_ver`, extension tables). Adding a new architecture requires coordinated updates in several places.
  - Extension parsing is intentionally strict: extensions must be alphabetically ordered, and add/remove ordering matters. That is easy to break in tests or user-facing docs.
  - REL vs RELA behavior is subtle throughout (`section->use_rela_p`, addend rewriting, limited immediate fields). Study these paths carefully before changing relocation semantics.
  - `arm_tc_equal_in_insn` is a small but useful diagnostic feature: it warns once per symbol when assignments create names matching ARM mnemonics, catching confusing source mistakes.
