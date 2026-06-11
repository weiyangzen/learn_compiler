## `sources/binutils-gdb/gas/config/loongarch-lex-wrapper.c`
- Purpose: tiny translation-unit wrapper that includes `config.h` and then directly includes `config/loongarch-lex.c`.
- Important symbols/configuration: no symbols are declared here; the key behavior is compile-time inclusion of the lexer implementation under the current config environment.
- Dependencies: depends entirely on `config.h` and the generated/maintained `loongarch-lex.c` body.
- Integration role: gives GAS a standalone C source file for the LoongArch lexer without duplicating code or adding logic.
- Risks/study notes: direct `.c` inclusion means build behavior is sensitive to include order, macro environment, and ODR-style duplication mistakes if the same lexer body is compiled elsewhere.

## `sources/binutils-gdb/gas/config/loongarch-lex.h`
- Purpose: public interface for the LoongArch lexer/parser entrypoints used by other GAS code.
- Important symbols/configuration: `yy_scan_string`, `yy_delete_buffer`, `get_internal_label`, and `loongarch_parse_expr`. `loongarch_parse_expr` exposes relocation-stack and immediate-value outputs, so it is the key expression parsing API.
- Dependencies: relies on external GAS types not declared here, notably `expressionS`, `reloc_info`, `offsetT`, and Flex’s `yy_buffer_state`.
- Integration role: bridges generic assembler code and the LoongArch-specific lexical/parser implementation.
- Risks/study notes: this header is not self-contained; consumers must already include definitions for GAS expression and relocation types. That tight coupling is typical in GAS but fragile for reuse/testing.

## `sources/binutils-gdb/gas/config/m68k-parse.h`
- Purpose: shared ABI between the m68k parser (`m68k.y`) and assembler backend (`tc-m68k.c`) for registers, operand forms, sizes, PIC relocation tags, and parsed operand structures.
- Important symbols/configuration: large `enum m68k_register` with ordering constraints called out in comments; `enum m68k_size`; `struct m68k_indexreg`, `struct m68k_exp`, `struct m68k_op`; parser entrypoint `m68k_ip_op`; global `flag_reg_prefix_optional`.
- Dependencies: uses GAS core types like `expressionS`; `OBJ_ELF` gates PIC relocation support via `enum pic_relocation`.
- Integration role: effectively defines the parser/backend contract for operand decoding, including special register classes, register lists, displacement expressions, and MAC/EMAC-specific syntax.
- Risks/study notes: several comments document required enum contiguity/grouping for downstream instruction encoding logic (`DATA/ADDR`, movec register block, half-register ordering). These are latent ABI constraints: reordering entries can silently break assembler semantics.

## `sources/binutils-gdb/gas/config/obj-aout.c`
- Purpose: implements GAS object-format hooks and pseudo-ops for a.out output.
- Important symbols/configuration: `obj_aout_frob_symbol`, `obj_aout_frob_file_before_fix`, pseudo-op handlers `obj_aout_line`, `obj_aout_weak`, `obj_aout_type`, `aout_pop_insert`, and under `USE_EMULATIONS` the `aout_format_ops` table.
- Dependencies: heavy use of GAS/BFD symbol and section APIs (`symbol_get_bfdsym`, `aout_symbol`, `bfd_set_section_contents`, `exec_hdr`, `BSF_*`, `N_*` types). Pseudo parsing depends on input helpers like `get_symbol_name`, `expression`, `s_ignore`.
- Integration role: finalizes a.out symbol typing/flags, handles a.out-specific weak/type directives, and forces section VMAs/file extents before reloc processing.
- Risks/study notes: symbol handling mixes semantic validation with backend encoding, especially around set-members (`N_SET*`), indirects (`N_INDR`), warnings, and weak/common incompatibility. `aout_pseudo_table` contains duplicate `"line"`/`"ln"` entries with both real handlers and ignored COFF-debug variants; order matters in `pop_insert` interpretation and is worth checking in the dispatcher.

## `sources/binutils-gdb/gas/config/obj-aout.h`
- Purpose: a.out format configuration header wiring GAS generic hooks/macros to a.out implementations.
- Important symbols/configuration: `OBJ_AOUT`, `OUTPUT_FLAVOR`, symbol field access macros `S_SET_OTHER/S_SET_TYPE/S_SET_DESC` and getters, hook macros like `obj_frob_symbol`, `obj_frob_file_before_fix`, `obj_sec_sym_ok_for_reloc`, `AOUT_STABS`.
- Dependencies: pulls in `targ-cpu.h` and `bfd/libaout.h`; assumes GAS symbol helpers and global section pointers exist.
- Integration role: this is the compile-time shim that lets generic GAS code treat a.out as one selectable object backend.
- Risks/study notes: nearly all behavior is macro-driven, so include order and multiple-object-format builds matter. `obj_sec_sym_ok_for_reloc(SEC) 1` is permissive and format-specific.

## `sources/binutils-gdb/gas/config/obj-coff-seh-shared.c`
- Purpose: shared helpers for COFF SEH support, mainly managing derived `.pdata`/`.xdata` sections and common directive validation helpers.
- Important symbols/configuration: global state `seh_ctx_cur`, `seh_hash`, `x_segcur`, `p_segcur`; helpers `get_pxdata_name`, `make_pxdata_seg`, `seh_hash_find_or_make`, `seh_validate_seg`, `switch_xdata`, `switch_pdata`, `verify_context`, `skip_whitespace_and_comma`.
- Dependencies: depends on `obj-coff-seh.h`, GAS section APIs (`subseg_new`, `subseg_set`), BFD section naming/flags, and string-hash helpers.
- Integration role: abstracts section naming, section creation, and current-context validation away from architecture-specific SEH directive parsing.
- Risks/study notes: maintains mutable global state across directives; incorrect nesting or missing cleanup could poison later directives. Derived section naming intentionally preserves suffixes after `.` or `$`, which is important for PE/COFF subsection conventions and linkonce behavior.

## `sources/binutils-gdb/gas/config/obj-coff-seh.c`
- Purpose: parses `.seh_*` directives and emits COFF `.pdata`/`.xdata` unwind metadata for x64, ARM, MIPS-family targets.
- Important symbols/configuration: target classifier `seh_get_target_kind`; directive handlers like `obj_coff_seh_proc`, `obj_coff_seh_endproc`, `obj_coff_seh_handler`, `obj_coff_seh_endprologue`, x64 builders `seh_x64_make_prologue_element`, `seh_x64_read_reg`, `obj_coff_seh_pushreg/save/stackalloc/setframe/pushframe`; emitters `seh_x64_write_function_xdata`, `seh_arm_write_function_pdata`, `write_function_pdata`.
- Dependencies: depends on shared SEH globals/helpers from the included shared file and on many GAS emit/expression primitives (`emit_expr`, `symbol_temp_new_now`, `frag_align`, `md_number_to_chars`).
- Integration role: converts assembler pseudo-ops into backend-neutral `seh_context` state and finally serialized unwind tables in COFF sections.
- Risks/study notes: target gating is strict but asymmetric: some directives warn-and-ignore, others hard-error on malformed state. x64 encoding logic has compact range/alignment rules that mirror PE unwind ABI; off-by-one or scale mistakes here would corrupt unwind info silently. Context lifetime is manual and finalized both on `.seh_endproc` and EOF error path.

## `sources/binutils-gdb/gas/config/obj-coff-seh.h`
- Purpose: shared declarations/macros for COFF SEH pseudo-op support and in-memory unwind context structures.
- Important symbols/configuration: `SEH_CMDS` macro injects pseudo-op table entries; `seh_prologue_element`, `seh_context`, `seh_kind`; copied PE unwind constants like `UNW_FLAG_*`, `UWOP_*`, `PEX64_*`.
- Dependencies: assumes GAS core types `segT`, `symbolS`, `expressionS`, `offsetT`; conditionally avoids including `coff/pe.h` by re-declaring needed constants.
- Integration role: forms the contract between the shared helper source, parser/emitter source, and `obj-coff.c` inclusion site.
- Risks/study notes: it intentionally duplicates ABI constants from PE headers; divergence from `coff/pe.h` would be dangerous. The many `static` forward declarations are tailored to `.c` inclusion inside `obj-coff.c`, not normal separate compilation.

## `sources/binutils-gdb/gas/config/obj-coff.c`
- Purpose: main COFF object-format implementation for GAS, including section handling, `.def/.endef` debug symbols, line numbers, weak/common handling, PE extensions, and embedded SEH support.
- Important symbols/configuration: included SEH sources; stack helper type/functions; tag table helpers; directive handlers like `obj_coff_bss`, `obj_coff_def/endef/dim/line/size/scl/tag/type/val/section/ident/ln/loc/weak`; symbol hooks `coff_obj_symbol_new_hook`, `coff_obj_symbol_clone_hook`, `coff_frob_symbol`; section finalization `coff_frob_section`, `coff_adjust_section_syms`, `obj_coff_finalize_section_relocs`; `coff_format_ops`.
- Dependencies: deep dependence on BFD COFF internals (`combined_entry_type`, aux entry layout), GAS symbol-chain machinery, fragment/reloc handling, and platform feature macros like `TE_PE`, `OBJ_XCOFF`.
- Integration role: this is the central COFF backend, mapping generic GAS parsing and symbol models to COFF-native symbol tables, aux entries, section headers, reloc counts, and debug records.
- Risks/study notes: this file is stateful and dense. Debug symbol merging via `.def/.endef` is subtle, especially around functions, tags, forwarded `.val`, and symbol order constraints. `obj_coff_section` implements permissive flag parsing but warns on changed attributes later; section identity and auxiliary metadata are easy to break. PE weak-symbol handling uses synthetic alternate symbols with naming conventions, so symbol lifecycle bugs here can affect linker-visible behavior.

## `sources/binutils-gdb/gas/config/obj-coff.h`
- Purpose: COFF backend configuration header exposing macros, aux-entry accessors, symbol-flag bits, and hook bindings used by generic GAS code.
- Important symbols/configuration: `OBJ_COFF`, target-format selection blocks, `OBJ_COFF_MAX_AUXENTRIES`, `SYM_AUXENT/SYM_AUXINFO`, many `SA_GET_/SA_SET_` macros for COFF aux fields, `SF_*` internal symbol flags, hook macros like `obj_frob_symbol`, `obj_frob_section`, `FINALIZE_SECTION_RELOCS`.
- Dependencies: includes `coff/internal.h`, target-specific COFF headers, `bfd/libcoff.h`; expects GAS symbol/object storage model.
- Integration role: compile-time adaptation layer between generic assembler flows and COFF’s richer native symbol/aux schema.
- Risks/study notes: many invariants are encoded as macros rather than functions, so misuse is hard to debug. `OBJ_COPY_SYMBOL_ATTRIBUTES` has TE/I386AIX-specific semantics for forwarded segments. The header also exposes SEH finalization hook wiring via `obj_coff_generate_pdata`.

## `sources/binutils-gdb/gas/config/obj-ecoff.c`
- Purpose: ECOFF object-format glue layer; delegates most real work to generic ECOFF support while providing format hooks, section ordering/VMA setup, and pseudo-op registration.
- Important symbols/configuration: `ecoff_frob_file_before_fix`, `ecoff_frob_file`, `obj_ecoff_set_ext`, `obj_pseudo_table`, and `ecoff_format_ops`.
- Dependencies: depends on generic ECOFF support functions/types (`ecoff_build_debug`, `ecoff_frob_symbol`, `ecoff_directive_*`, `bfd_ecoff_set_gp_value`, `bfd_ecoff_set_regmasks`) plus target globals for MIPS/Alpha register masks and GP.
- Integration role: arranges section ordering/VMA policy, register-mask emission, and swapping of ECOFF debug data into BFD’s expected structures.
- Risks/study notes: section ordering is explicitly “magic” for Alpha/MIPS and linker-sensitive. The code removes/reinserts sections in BFD lists, so correctness depends on exact section-name matching. Most debugging directives are delegated, so this file is primarily integration scaffolding.

## `sources/binutils-gdb/gas/config/obj-ecoff.h`
- Purpose: ECOFF configuration header binding generic GAS object hooks to ECOFF implementations and defining per-symbol object storage.
- Important symbols/configuration: `OBJ_ECOFF`, `ECOFF_DEBUGGING`, `struct ecoff_sy_obj`, hook macros `obj_frob_symbol`, `obj_frob_file_before_fix`, `obj_frob_file`, `obj_app_file`, `OBJ_PROCESS_STAB`.
- Dependencies: includes `ecoff.h`, `targ-cpu.h`; relies on ECOFF generic functions declared elsewhere.
- Integration role: enables GAS to treat ECOFF as an object backend while reusing generic ECOFF debugging infrastructure.
- Risks/study notes: very thin wrapper, but it changes behavior materially by routing stabs and file switches into ECOFF rather than generic ELF/COFF paths.

## `sources/binutils-gdb/gas/config/obj-elf-attr.c`
- Purpose: parser and recorder for ELF object attribute directives, supporting both legacy v1 attributes and newer v2 subsection-based attributes when enabled.
- Important symbols/configuration: rich local variant types for parsed arguments; v1 tracking via `recorded_attribute_info_t`, `oav1_attr_record_seen`, `oav1_attr_seen`; token/argument parsing via `obj_attr_parse_arg`, `obj_attr_parse_args`, `vendor_attribute_parse_args`, `vendor_subsection_parse_args`; v2 recorders `obj_attr_v2_record`, `obj_attr_v2_subsection_record`; public handlers `obj_attr_process_attribute`, `obj_attr_process_subsection`, `obj_elf_gnu_attribute`, `obj_elf_gnu_subsection`.
- Dependencies: depends on GAS expression/string parsing, symbol lookup, and ELF backend attribute helpers such as `bfd_elf_new_obj_attr`, `bfd_elf_obj_attr_v2_init`, `bfd_obj_attr_v2_find_by_tag`, backend subsection metadata queries.
- Integration role: converts textual `.gnu_attribute` and `.gnu_subsection` directives into backend-owned attribute structures stored on `stdoutput`.
- Risks/study notes: this parser is strict and type-driven. Identifier resolution has multiple paths: built-in keywords, backend-known tags, then assembler symbol table. v2 forbids attribute redefinition with differing values and requires subsection declaration before attributes. The `skip_whitespace` macro only advances one char per invocation, so callers rely on repeated use patterns rather than a full loop.

## `sources/binutils-gdb/gas/config/obj-elf-attr.h`
- Purpose: feature-gating and public declarations for ELF object-attribute parsing support.
- Important symbols/configuration: `TC_OBJ_ATTR_v1`, `TC_OBJ_ATTR_v2`, derived `TC_OBJ_ATTR`, optional v1 lifecycle/query functions, public parsers `obj_attr_process_attribute`, `obj_attr_process_subsection`, `obj_elf_gnu_attribute`, `obj_elf_gnu_subsection`.
- Dependencies: includes `as.h` and assumes object-attribute types such as `obj_attr_vendor_t`/`obj_attr_tag_t` are already available through broader ELF/BFD includes.
- Integration role: lets `obj-elf.c` and backend code compile in only the object-attribute features supported for the target.
- Risks/study notes: almost entirely compile-time plumbing; behavior changes significantly based on `TC_OBJ_ATTR_v1/v2` defines.

## `sources/binutils-gdb/gas/config/obj-elf.c`
- Purpose: main ELF object-format implementation for GAS, including pseudo-op registration, section switching/creation, symbol attributes (`.type`, `.size`, visibility, `.symver`), common/tls-common handling, group sections, optional ECOFF debug interop, and final file fixups.
- Important symbols/configuration: `elf_pseudo_table` and `ecoff_debug_pseudo_table`; section/group state via `previous_section`, `section_stack`, `groups`; core section logic in `change_section`, `obj_elf_section`, `obj_elf_parse_section_letters`; symbol handlers `elf_file_symbol`, `elf_common_parse`, `obj_elf_local/weak/visibility/symver/type/size/ident`; group support `elf_set_group_name`, `elf_adjust_symtab`; file hooks `elf_frob_symbol`, `elf_frob_file_before_adjust`, `elf_frob_file_after_relocs`, `elf_begin`, `elf_end`; `elf_format_ops`.
- Dependencies: broad dependence on GAS core, BFD ELF backend APIs, optional ECOFF debug helpers, DWARF2, ginsn/SCFI support, and target-specific ELF headers/macros.
- Integration role: this is the dominant ELF backend glue, translating assembler directives into ELF section headers, symbol table attributes, versioned aliases, COMDAT/group metadata, debug notes, and post-reloc fixups.
- Risks/study notes: section parsing is highly stateful and supports many dialects; special-section heuristics and compatibility exceptions are encoded inline. `.symver` handling can rename, clone, hide, localize, or remove symbols late in processing, which is easy to misread. Group sections are built in multiple phases: membership tracked during assembly, synthetic `.group` sections emitted later. Object-attribute initialization/cleanup is also tied into `elf_begin`/`elf_end`.

## `sources/binutils-gdb/gas/config/obj-elf.h`
- Purpose: ELF backend configuration header exposing object-format hooks, per-symbol extra state, ELF section-match metadata, and helper macros for generic GAS code.
- Important symbols/configuration: `OBJ_ELF`, `struct elf_obj_sy`, `struct elf_section_match`, `S_GET_SIZE/S_SET_SIZE`, `S_GET_ALIGN/S_SET_ALIGN`, `S_GET_OTHER/S_SET_OTHER`, hook macros for begin/end/app-file/frob-symbol/adjust-symtab, stab-section policy, ECOFF-debug compatibility hooks.
- Dependencies: includes `bfd/elf-bfd.h`, `targ-cpu.h`, `obj-elf-attr.h`; conditionally references ECOFF types and target debug flags.
- Integration role: the compile-time contract for ELF builds, letting generic GAS invoke ELF-specific symbol copying, section safety rules, common parsing, group naming, and optional ECOFF interop.
- Risks/study notes: `struct elf_obj_sy` stores deferred `.size` expressions and versioning metadata that are resolved late in `elf_frob_symbol`/`elf_frob_file_before_adjust`. The header also conditionally rewires stab handling when `ECOFF_DEBUGGING` is active, so debugging behavior is target/mode dependent even under ELF.
