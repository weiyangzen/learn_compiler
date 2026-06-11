## `sources/binutils-gdb/gas/aclocal.m4`
- Generated Automake/Autoconf macro bundle for GAS configure-time behavior, pinned to `autoconf 2.69` and `automake 1.15.1`; it is build-system source, not runtime assembler logic.
- Important macros here set up dependency tracking, auxiliary tool paths, conditional variables, silent rules, install helpers, tar creation, sanity checks, and `AM_INIT_AUTOMAKE`; `AC_PROG_CC` is wrapped to force `_AM_PROG_CC_C_O`.
- Dependencies are almost entirely external build tooling plus included macro files from sibling trees such as `../bfd/*.m4`, `../config/*.m4`, and libtool macros; this file is effectively the GAS configure macro aggregation point.
- Integration role: drives generation of `configure`, `Makefile.in`, dependency file bootstrapping, install-strip behavior, and cross-platform portability probes before any GAS code is compiled.
- Risks/study notes: generated file version skew is explicitly warned about; absolute aux-dir expansion hurts relocatability of configured trees; large portions are Automake internals, so manual edits are fragile and should usually be made in source `.m4` inputs instead.

## `sources/binutils-gdb/gas/app.c`
- Implements GAS’s assembler preprocessor/scrubber: whitespace normalization, comment stripping, quote/string handling, CPP-style `# line` translation, and a stateful stream interface via `do_scrub_chars`.
- Key symbols: `lex[256]` character classification table, `do_scrub_begin`, `do_scrub_chars`, `app_push`/`app_pop`, `scan_for_multibyte_characters`, and saved global scrubber state such as `state`, `saved_input`, `end_state`, `last_char`.
- Dependencies: `as.h` plus many target/config macros (`TC_M68K`, `TC_ARM`, `OBJ_ELF`, `DOUBLEBAR_PARALLEL`, `NO_PSEUDO_DOT`, `tc_comment_chars`, etc.); warnings flow through `as_warn`/`as_where`.
- Integration role: sits directly in the input pipeline, transforming raw source before parsing, while preserving enough state to survive chunked reads and nested `.include` processing.
- Risks: this is heavily macro-conditional and state-machine driven, so target-specific changes can easily perturb generic lexing; `.end`, `.symver`, and m68k `.mri` detection are handwritten recognizers embedded in the scrub loop; multibyte warnings are capped globally, so diagnostics intentionally degrade after repeated hits.
- Study notes: understand state numbers and transitions first; `GET`/`UNGET`/`PUT` plus `tofull`/`fromeof` labels are the control-flow backbone.

## `sources/binutils-gdb/gas/as.c`
- Main GAS program: early setup, option parsing, emulation selection, output/file initialization, assembly pass orchestration, debug/fixup finalization, and process exit behavior.
- Important symbols: global option state like `debug_type`, `flag_dwarf_cie_version`, `dwarf_level`, `flag_use_elf_stt_common`, `flag_generate_build_notes`; core functions `parse_args`, `gas_early_init`, `gas_init`, `perform_an_assembly_pass`, `main`.
- Dependencies span most assembler subsystems through headers such as `subsegs.h`, `macro.h`, `dwarf2dbg.h`, `dw2gencfi.h`, `codeview.h`, `write.h`, `ginsn.h`, plus target hooks like `md_parse_option`, `md_begin`, `md_finish`, `tc_init_after_args`.
- Integration role: this is the top-level coordinator connecting command-line policy, target/backend hooks, BFD output creation, source reading, object writing, dependency-file generation, listings, DWARF/CodeView/SFrame emission, and error policy.
- Risks: `parse_args` mutates option arguments in-place for `--defsym`; many behaviors are target/format gated, so supported flags vary significantly by build; output-vs-input same-file checks rely on `stat` semantics and only guard regular files.
- Study notes: option handling is centralized here, but semantics frequently defer to backend hooks or globals declared in `as.h`; initialization ordering matters because some symbol/section work requires `stdoutput` to exist.

## `sources/binutils-gdb/gas/as.h`
- Central GAS global header defining shared types, flags, assertions, subsystem prototypes, section/relaxation abstractions, and many machine-independent defaults.
- Important contents: `OPTION_STD_BASE`/`OPTION_MD_BASE`, `gas_assert`/`abort` redirection to `as_abort`, `segT`, `valueT`, `relax_stateT`, global option flags (`flag_no_comments`, `flag_mri`, `flag_compress_debug`, `flag_gen_sframe`, etc.), debug enums, and broad function prototypes for scrubbing, subsegs, dependencies, diagnostics, and expression helpers.
- Dependencies: includes `config.h`, libc headers, BFD/libiberty, internationalization wrapper `asintl.h`, expression/target headers (`expr.h`, `targ-env.h`, `tc.h`, `obj.h`), and many GAS subsystem headers.
- Integration role: provides the contract surface that lets otherwise separate modules share assembler state and target-independent concepts.
- Risks: pervasive globals and compile-time macros mean behavior is widely configurable but tightly coupled; many defaults are defined here when targets do not override them, so subtle backend omissions can silently fall back to generic behavior.
- Study notes: this header is the quickest map of assembler-wide state and extension points; the `COMMON` pattern controls whether globals are defined or declared.

## `sources/binutils-gdb/gas/asintl.h`
- Thin GAS-specific gettext wrapper that normalizes message translation behavior with and without NLS enabled.
- Important symbols are `_`, `N_`, `gettext`, `ngettext`, `textdomain`, and `bindtextdomain`; when `ENABLE_NLS` is off, these collapse to identity/no-op macros.
- Dependencies: `<locale.h>` always, `<libintl.h>` only when `ENABLE_NLS`; it also suppresses accidental `libintl.h` inclusion on Solaris-like setups when NLS is disabled.
- Integration role: all user-facing diagnostics in GAS can include this header transitively and remain portable across translated/non-translated builds.
- Risks/study notes: behavior is compile-time selected, so message formatting logic must not depend on side effects of the dummy macros.

## `sources/binutils-gdb/gas/atof-generic.c`
- Converts decimal textual floating-point literals into GAS’s generic internal `FLONUM_TYPE` representation for later target-specific encoding.
- Important logic: front-end parsing in `atof_generic`, handling of `nan`/`inf`, decimal/exponent scanning, truncation of excess digits, conversion of digit strings into `LITTLENUM_TYPE` bignums, and scaling by powers of ten via `flonum_*` helpers.
- Dependencies: `as.h`, `safe-ctype.h`, `limits.h`, `flag_m68k_mri`, `LITTLENUM_*` constants, and external flonum tables/functions such as `flonum_positive_powers_of_ten`, `flonum_multip`, `flonum_copy`.
- Integration role: this is the target-independent numeric parser used before architecture-specific float packing (`ieee_md_atof`, `vax_md_atof`, etc.).
- Risks: arithmetic is intentionally approximate beyond a capped useful-digit count; exponent overflow is tracked but the function still does substantial work; MRI mode changes accepted underscore handling; memory management is manual for temporary big-number buffers.
- Study notes: the key split is “parse decimal string” then “convert digits to binary integer” then “multiply by binary power-of-ten representation”.

## `sources/binutils-gdb/gas/bignum.h`
- Defines the base “littlenum” representation used by GAS arbitrary-precision integer and floating helpers.
- Important configuration: 16-bit `LITTLENUM_TYPE`, `LITTLENUM_NUMBER_OF_BITS`, `LITTLENUM_RADIX`, `LITTLENUM_MASK`, and `CHARS_PER_LITTLENUM`.
- Dependencies are minimal; consumers rely on these constants for storage layout and arithmetic.
- Integration role: ABI-relevant internal numeric format shared across flonum/bignum code paths.
- Risks/study notes: changing these constants would have wide algorithmic impact; many routines assume this exact radix/bit-width relationship.

## `sources/binutils-gdb/gas/bit_fix.h`
- Declares `struct bit_fix`, GAS metadata for fixups that insert values into non-byte-aligned bitfields.
- Important fields: field size/offset, base/base adjustment, signed min/max bounds, and `fx_bit_add` OR-mask for cases like ns32k Huffman/prefix encoding.
- Dependencies: standalone header, used by architectures that need bitfield relocation/fixup semantics beyond 1/2/4-byte slots.
- Integration role: supports target backends that encode immediates/displacements into instruction bitfields.
- Risks/study notes: entirely declarative here; semantics depend on downstream fixup consumers, so this file is mainly structure contract.

## `sources/binutils-gdb/gas/cgen.c`
- GAS integration layer for CGEN-generated assemblers: operand parsing, queued fixups, instruction emission, reloc generation, and fixup application.
- Important symbols: `gas_cgen_cpu_desc`, `fixups[]`, `gas_cgen_parse_operand`, `gas_cgen_finish_insn`, `gas_cgen_md_apply_fix`, `gas_cgen_tc_gen_reloc`, plus saved-fixup-chain helpers.
- Dependencies: `as.h`, CGEN headers (`cgen-desc.h`, `cgen.h`), symbol/subseg/DWARF subsystems, and target hooks like `md_cgen_lookup_reloc`, optionally `md_cgen_record_fixup_exp`; complex relocation logic is gated by `OBJ_COMPLEX_RELC`.
- Integration role: bridges generic GAS expression/fixup machinery with CGEN’s operand/insn descriptions, allowing generated ISA descriptions to reuse GAS backend infrastructure.
- Risks: queued fixups are bounded by `GAS_CGEN_MAX_FIXUPS`; complex reloc handling builds expression symbols and encoded RELC addends with nontrivial recursion; correctness depends on operand metadata such as `CGEN_OPERAND_PCREL_ADDR`, `RELAX`, and field layouts.
- Study notes: read in order `gas_cgen_parse_operand` -> `queue_fixup*` -> `gas_cgen_finish_insn` -> `gas_cgen_md_apply_fix`; that is the end-to-end operand/fixup lifecycle.

## `sources/binutils-gdb/gas/cgen.h`
- Public header for the CGEN/GAS bridge, exposing the CPU descriptor, fixup limits, result structures, and API entry points.
- Important definitions: `GAS_CGEN_MAX_FIXUPS`, `finished_insnS`, saved-fixup-chain API, fixup recording APIs, relocation helpers, and the required target hook `md_cgen_lookup_reloc`.
- Dependencies: CGEN types plus GAS core types like `fragS`, `fixS`, `expressionS`, `segT`, `arelent`.
- Integration role: defines the contract target `tc-*` code uses when driven by CGEN-generated instruction descriptions.
- Risks/study notes: this header codifies narrow fixed-size arrays, so ports with unusual fixup counts must override `GAS_CGEN_MAX_FIXUPS`.

## `sources/binutils-gdb/gas/codeview.c`
- Implements CodeView debug subsection emission for PE/COFF targets with `O_secrel` support; otherwise compiles to no-op stubs.
- Important structures: in-memory linked lists for `line`, `line_file`, `line_block`, and `source_file`; core routines `codeview_generate_asm_lineno`, `codeview_finish`, `write_string_table`, `write_checksums`, `write_lines_info`, `write_symbols_info`, plus compressed integer helpers.
- Dependencies: `as.h`, `codeview.h`, `subsegs.h`, `filenames.h`, `md5.h`, fragment/section APIs, and source-position queries via `as_where`.
- Integration role: records per-fragment source line mappings during assembly, then emits `.debug$S` with CodeView C13 subsections containing strings, file checksums, line blocks, and assembler metadata.
- Risks: file MD5 computation opens original source paths during assembly finalization; linked-list state is freed while emitting, so `codeview_finish` is one-shot; processor support is explicitly limited to i386/x86-64 and AArch64 in `target_processor`.
- Study notes: `codeview_generate_asm_lineno` groups lines by current fragment, not just by file; emitted relocations are `.secrel32` and `.secidx`, matching CodeView section-relative addressing.

## `sources/binutils-gdb/gas/codeview.h`
- Declares CodeView constants, wire-format structs, and emission helpers used by the PE debug implementation.
- Important contents: subsection IDs (`DEBUG_S_*`), symbol kinds (`S_OBJNAME`, `S_COMPILE3`), machine IDs (`CV_CFL_*`), checksum type, and packed structs mirroring Microsoft CodeView/PDB layouts.
- Dependencies: relies on `offsetT` from GAS headers and Microsoft format compatibility comments; `ATTRIBUTE_PACKED` is used where layout is externally defined.
- Integration role: shared ABI/schema definition between GAS emission code and the produced `.debug$S` binary format.
- Risks/study notes: field sizes/layout are externally constrained; any mismatch breaks consumer compatibility.

## `sources/binutils-gdb/gas/compress-debug.c`
- Small compression backend abstraction used to compress debug sections with zlib or, when configured, zstd.
- Important functions: `compress_init`, `compress_data`, and `compress_finish`; zstd uses `ZSTD_compressStream2`, zlib uses a static `z_stream_s` plus `deflate`.
- Dependencies: `config.h`, zlib always, zstd conditionally via `HAVE_ZSTD`, and the companion header.
- Integration role: provides streaming compression over frag data rather than whole-buffer compression, fitting GAS’s obstack/fragment emission model.
- Risks: zlib path uses a single static stream object, so the implementation is not reentrant; zstd code is compiled away if unavailable even if `use_zstd` is requested at runtime; error reporting is reduced to `-1`.
- Study notes: lifecycle is explicit init -> repeated data -> repeated finish-until-done.

## `sources/binutils-gdb/gas/compress-debug.h`
- Header for the debug-compression abstraction.
- Important API: opaque context from `compress_init(bool)`, streaming `compress_data`, and terminating `compress_finish`.
- Dependencies: only `<stdbool.h>` and forward declaration of `struct z_stream_s`.
- Integration role: isolates callers from zlib/zstd details.
- Risks/study notes: intentionally minimal; callers must manage output-buffer refill loops based on the integer return protocol.

## `sources/binutils-gdb/gas/cond.c`
- Implements conditional assembly pseudo-ops and conditional-state tracking, including `.if*`, `.else`, `.elseif`, `.endif`, and macro-exit cleanup behavior.
- Important symbols: `struct conditional_frame`, global `current_cframe`, `s_ifdef`, `s_if`, `s_ifb`, `s_ifc`, `s_ifeqs`, `s_else`, `s_elseif`, `s_endif`, `ignore_input`, `cond_finish_check`, `cond_exit_macro`.
- Dependencies: `as.h`, `sb.h`, `macro.h`, and an `obstack` used as a stack allocator; diagnostics rely on `as_where` for precise source locations.
- Integration role: determines whether input lines should be skipped while preserving nesting, listing behavior, MRI syntax quirks, and macro-boundary correctness.
- Risks: control state is global and tied to macro nesting, so incorrect push/pop logic would desynchronize parsing; `ignore_input` special-cases a small set of directives that must still be parsed inside dead branches; MRI mode alters operand/comment parsing.
- Study notes: `dead_tree` versus `ignoring` is the key distinction for `.elseif` chains; `cond_finish_check` is the safeguard against unterminated conditionals at macro or EOF boundaries.

## `sources/binutils-gdb/gas/config.in`
- Autoheader-generated template for `config.h`, listing the compile-time feature macros that shape GAS behavior across platforms, targets, and enabled subsystems.
- Important configuration knobs visible here include emulation support, object format families (`OBJ_MAYBE_*`), debug compression defaults, NLS, CGEN, zstd availability, SFrame defaults, target identity macros, and many per-target default options.
- Dependencies: consumed by configure-generated `config.h`; included early by `as.h`, which depends on many of these macros for conditional compilation and defaults.
- Integration role: this is the top-level build configuration schema for the GAS subtree.
- Risks/study notes: many runtime-visible behaviors in other files are compile-time selected here; because this is a template, actual behavior depends on the configured/generated `config.h`, not this file alone.
