## `sources/binutils-gdb/gas/configure.ac`
- Purpose: top-level Autoconf recipe for `gas`; selects target/backend configuration, emits `config.h`, `Makefile`, generated include shims, and platform-specific init files.
- Important configuration: `--enable-targets`, `--enable-checking`, `--enable-leak-check`, compressed debug defaults, x86 TLS checking, ELF `STT_COMMON`, default SFrame generation, GNU build notes, MIPS Loongson3 LLSC fix, x86 used-note generation, RISC-V attributes, and `--with-cpu`.
- Target integration: sources `configure.tgt` per canonical target, derives `target_cpu_type`, `obj_format`, `te_file`, `emulations`, `extra_objects`, and target macros like `DEFAULT_ARCH`, `MIPS_*`, `DEFAULT_RISCV_*`, `TARGET_*`.
- Dependencies: binutils/BFD macro layer (`version.m4`, `development.sh`, `AM_ZLIB`, `AC_ZSTD`, `BFD_BINARY_FOPEN`), libtool, gettext, yacc/lex, and per-target config files under `config/`.
- Build products: generates wrapper headers `targ-cpu.h`, `obj-format.h`, `targ-env.h`, `itbl-cpu.h`, optionally `cgen-desc.h`; these are central to later compilation-unit indirection.
- Risks: target behavior is heavily compile-time-default driven, so feature changes can silently alter assembler output defaults across arches; MIPS/RISC-V/x86 paths are especially policy-rich.
- Study notes: read this alongside `configure.tgt` and per-target `config/tc-*.c`/`obj-*.c` to understand how one canonical target expands into parser, object-format, emulation, and debug-feature behavior.

## `sources/binutils-gdb/gas/debug.c`
- Purpose: debug-only dump helpers for assembler fragment chains and fragment contents.
- Important symbols: `dmp_frags`, `dmp_frag`, `var_chars`.
- Dependencies: `as.h`, `subsegs.h`, global assembler state such as `stdoutput`, `seg_info`, fragment/section types, and fragment enums like `rs_align`, `rs_fill`, `rs_org`, `rs_machine_dependent`.
- Integration role: developer diagnostics for internal frag layout; prints section/subsegment traversal and raw fragment metadata/literals.
- Risks: uses `%x` for pointer-like values (`fp`, `fr_symbol`, `fr_literal`), which is non-portable on wide-pointer hosts; only recognizes `SEG_DATA` and `SEG_TEXT`, so output for other sections is coarse.
- Study notes: useful for understanding how GAS lowers emitted code/data into frag chains before relaxation and writeout.

## `sources/binutils-gdb/gas/dep-in.sed`
- Purpose: post-processes dependency output into the assembler’s preferred Makefile dependency format.
- Important transformations: joins backslash-newline continuations, rewrites source tree placeholders like `@INCDIR@`, `@BFDDIR@`, `@TOPDIR@`, strips many ubiquitous headers from dependency lists, normalizes whitespace, and rewrites each dependency line into a continued `A ... \` / `B` style format.
- Dependencies: assumes configure-substituted path tokens and a specific include/layout convention for generated headers like `targ-cpu.h`, `obj-format.h`, `targ-env.h`.
- Integration role: keeps generated dependency files short and stable by removing high-fanout common headers and source-root noise.
- Risks: filtering is regex-based and brittle; renaming headers or changing include topology can silently produce incomplete deps.
- Study notes: compare with `depend.c` if investigating how assembler-generated deps differ from build-system generated deps.

## `sources/binutils-gdb/gas/depend.c`
- Purpose: runtime dependency tracker for assembler input; records referenced files and writes a make-compatible dependency file.
- Important symbols: `start_dependencies`, `register_dependency`, `print_dependencies`, internal `quote_string_for_make`, `wrap_output`, `dep_chain`.
- Dependencies: `as.h`, `filenames.h`, allocation helpers (`XNEW`, `xstrdup`), filename comparison via `filename_cmp`, output name `out_file_name`, and `FOPEN_WT`.
- Integration role: supports dependency-emitting assembly modes by collecting unique filenames during parsing/include handling and flushing them at the end.
- Behavior details: preserves uniqueness by linear scan, quotes whitespace and `$` for GNU make semantics, wraps lines at `MAX_COLUMNS` 72.
- Risks: duplicate detection is O(n), acceptable for small include sets but not ideal at scale; comments note make-quoting edge cases for special characters remain imperfect.
- Study notes: the quoting logic is subtle and intentionally copied from GCC; any changes here need compatibility awareness with varied `make` implementations.

## `sources/binutils-gdb/gas/dw2gencfi.c`
- Purpose: core implementation for parsing `.cfi_*` directives, storing unwind instructions per FDE, and emitting `.eh_frame`, `.debug_frame`, compact EH, and optionally `.sframe`.
- Important symbols/configuration: `cfi_pseudo_table`; FDE/CIE builders (`cfi_new_fde`, `cfi_end_fde`, `select_cie_for_fde`); emitters (`output_cie`, `output_fde`, `output_cfi_insn`, `cfi_finish`); feature macros such as `TARGET_USE_CFIPOP`, `CFI_DIFF_EXPR_OK`, `DWARF2_FDE_RELOC_SIZE`, `DWARF2_EH_FRAME_READ_ONLY`, `SUPPORT_COMPACT_EH`, `TARGET_MULTIPLE_EH_FRAME_SECTIONS`.
- Dependencies: `as.h`, `dw2gencfi.h`, `subsegs.h`, `dwarf2dbg.h`, `gen-sframe.h`, BFD relocation lookup, frag/fixup machinery, section APIs, listing support, and many target hooks (`tc_cfi_*`, `md_fix_up_eh_frame`, `support_sframe_p`, `md_reg_eh_frame_to_debug_frame`).
- Integration role: bridges parsed assembler directives and backend-generated unwind metadata into ABI-relevant binary sections; also shares section-selection logic with SFrame generation.
- Behavior highlights: deduplicates compatible CIEs, tracks per-fragment CFI state, supports pcrel/difference-expression encodings, propagates link-once semantics into generated debug/unwind sections, and emits target/compact-EH-specific headers when enabled.
- Risks: highly macro- and target-hook-driven; behavior changes materially by target defines. State is global (`all_fde_data`, `last_fde`, `dwcfi_hash`, section flags), so ordering and open/close correctness matter. Error handling catches many malformed directive cases, but unsupported encodings often degrade into assembler diagnostics late.
- Study notes: read in layers: directive parsing, FDE/CIE storage, section selection, final emission. The compact EH and multi-section paths materially complicate control flow.

## `sources/binutils-gdb/gas/dw2gencfi.h`
- Purpose: public interface and shared data model for CFI generation.
- Important symbols: `cfi_pseudo_table`, `cfi_finish`, backend entry points like `cfi_add_CFA_*`, state structs `cfi_escape_data`, `cfi_insn_data`, `frch_cfi_data`, `fde_entry`, and section flags `CFI_EMIT_*`.
- Configuration macros: `SUPPORT_FRAME_LINKONCE`, `SUPPORT_COMPACT_EH`, `TARGET_MULTIPLE_EH_FRAME_SECTIONS`, `MULTIPLE_FRAME_SECTIONS`, plus target hook defaults for `tc_cfi_frame_initial_instructions`, `tc_cfi_startproc`, `tc_cfi_endproc`.
- Dependencies: `dwarf2.h` for DWARF constants and expression types; relies on assembler core types like `symbolS`, `segT`, `offsetT`, `bfd_byte`.
- Integration role: defines the ABI between generic CFI code and target backends, especially for custom unwind initialization and extra per-FDE/CIE fields.
- Risks: structure layout is conditional on compile-time macros, so any consumer must be built with the exact same feature defines.
- Study notes: this header is the compact map for understanding `dw2gencfi.c` data flow and target extension points.

## `sources/binutils-gdb/gas/dwarf2dbg.c`
- Purpose: DWARF line-table generator and fallback `.debug_info`/`.debug_abbrev`/`.debug_aranges`/range-list producer for assembler-generated debug info.
- Important symbols/configuration: `.file`/`.loc` handlers (`dwarf2_directive_filename`, `dwarf2_directive_loc`), instruction hooks (`dwarf2_emit_insn`, `dwarf2_emit_label`, `dwarf2_move_insn`), finishers (`dwarf2_finish`, `dwarf2dbg_final_check`), and format macros like `DWARF2_LINE_VERSION`, `DWARF2_LINE_OPCODE_BASE`, `DWARF2_USE_FIXED_ADVANCE_PC`.
- Dependencies: `as.h`, `safe-ctype.h`, `dwarf2dbg.h`, `dwarf2.h`, `subsegs.h`, `filenames.h`, BFD/section APIs, frag relaxation machinery, symbol expression resolver, listing APIs, and environment helpers like `getpwd`, `remap_debug_filename`.
- Integration role: records source locations against emitted labels/frags during assembly, then materializes DWARF sections at end-of-file; also cooperates with relaxation by using `rs_dwarf2dbg` variant frags.
- Behavior highlights: maintains per-segment/subsegment line-entry lists, directory/file tables with DWARF-5 support and optional MD5, view-number tracking/assertions, line program opcode sizing/relaxation, and synthetic CU DIEs when no compiler-supplied `.debug_info` exists.
- Risks: complex state machine with many global tables (`all_segs`, `files`, `dirs`, `current`, view symbols). View handling is especially subtle and deferred. Mixed user-supplied and GAS-generated debug info has explicit conflict paths. Relaxation-sensitive encoding must stay consistent across paired size/emit functions.
- Study notes: key concepts are split between parse-time collection, relax-time line delta encoding, and finish-time section emission. The comments around views, subsection chaining, and `flag_dwarf_sections` are especially important.

## `sources/binutils-gdb/gas/dwarf2dbg.h`
- Purpose: exported API and shared constants for DWARF line/debug generation.
- Important symbols: `struct dwarf2_line_info`, `.file`/`.loc` entry points, emit hooks, relax hooks (`dwarf2dbg_estimate_size_before_relax`, `dwarf2dbg_relax_frag`, `dwarf2dbg_convert_frag`), lifecycle (`dwarf2_init`, `dwarf2_finish`, `dwarf2dbg_final_check`), and `enum dwarf2_format`.
- Dependencies: includes `as.h`; consumers need assembler core types like `symbolS`, `fragS`, `addressT`.
- Integration role: connects parser, machine backends, and frag relaxer to generic DWARF emission code.
- Risks: semantics depend on global state managed in `dwarf2dbg.c`; callers must follow lifecycle and call emission hooks consistently per instruction/label.
- Study notes: use this header as the minimal entry map before diving into the much larger implementation in `dwarf2dbg.c`.
