## `sources/binutils-gdb/gprof/aclocal.m4`
- Purpose: generated `aclocal` macro bundle for `gprof`’s Autoconf/Automake build; it defines/overrides standard Automake macros and pulls in project-local `.m4` fragments at the end.
- Important symbols/config: `AM_INIT_AUTOMAKE`, `_AM_DEPENDENCIES`, `AM_SILENT_RULES`, `AM_MAINTAINER_MODE`, `_AM_PROG_TAR`, `AM_SANITY_CHECK`; hard-codes Automake `1.15.1` and warns if Autoconf is not `2.69`.
- Dependencies/integration: depends on Autoconf/Automake semantics plus included macros from sibling directories such as `../config/*.m4`, `../bfd/warning.m4`, and libtool macro files; this is build-system glue, not runtime code.
- Risks/study notes: generated file, so manual edits are fragile and likely overwritten by `autoreconf`; version skew is explicitly handled but not guaranteed safe; many behaviors here affect dependency tracking, auxiliary tool discovery, tarball generation, and cross-build install/strip behavior.

## `sources/binutils-gdb/gprof/alpha.c`
- Purpose: Alpha-specific static call discovery for `gprof`, scanning text bytes to infer arcs from machine instructions when dynamic arc data is absent/incomplete.
- Important symbols/config: `alpha_find_call`, opcode constants `OP_Jxx` and `OP_BSR`, jump function selectors, and static `indirect_child` used as a synthetic callee for indirect `jsr`/coroutine calls.
- Dependencies/integration: uses `core_bfd`, `core_text_space`, `core_text_sect`, `bfd_get_32`, `hist_check_address`, `sym_lookup`, `get_symtab`, and `arc_add`; `cg_arcs.c` calls the architecture hook via `find_call(...)` during call-graph assembly.
- Risks/study notes: only PC-relative `bsr` calls are resolved reliably, so inter-object or register-indirect calls collapse to `<indirect child>`; the displacement decode and `dest_pc - 8` allowance encode Alpha ABI/linker behavior; address validity depends on loaded text section layout.

## `sources/binutils-gdb/gprof/basic_blocks.c`
- Purpose: handles basic-block profile records in `gmon.out`, emits block counts, prints per-block execution reports, and produces annotated source listings with line/block execution summaries.
- Important symbols/config: user-facing globals `bb_annotate_all_lines`, `bb_min_calls`, `bb_table_length`; core entry points `bb_read_rec`, `bb_write_blocks`, `print_exec_counts`, `print_annotated_source`; helpers `cmp_bb`, `cmp_ncalls`, `annotate_with_count`.
- Dependencies/integration: relies on `gmon_io_*`, `GMON_TAG_BB_COUNT`, `get_symtab`, `sym_lookup`, `Source_File`, `annotate_source`, selection tables `syms[INCL_*]/[EXCL_*]`, and `NBBS`-sized per-symbol block arrays.
- Risks/study notes: version-0 `gmon` parsing has legacy-format branches and string skipping; execution counts are ignored unless `line_granularity` is enabled; `Source_File->line` is temporarily repurposed to hold `Sym *`/aggregate nodes, so lifecycle and ownership matter; several prints assume `bfd_vma` fits `unsigned long`.

## `sources/binutils-gdb/gprof/basic_blocks.h`
- Purpose: public interface for basic-block profiling support.
- Important symbols/config: exports the three option globals and functions `bb_read_rec`, `bb_write_blocks`, `bb_create_syms`, `print_annotated_source`, `print_exec_counts`.
- Dependencies/integration: header-level contract for other `gprof` units; it assumes `bool` and `FILE` are already available through broader project headers.
- Risks/study notes: `bb_create_syms` is declared but not shown here, so this header spans more implementation than the visible subset; useful as the minimal map of the basic-block feature surface.

## `sources/binutils-gdb/gprof/bb_exit_func.c`
- Purpose: runtime-side writer that dumps compiler-inserted basic-block counters from the `__bb_head` linked list into `gmon.out` or `gmon.cnt`.
- Important symbols/config: local `struct bb`, global `__bb_head`, function `__bb_exit_func`, conditional output name via `GEN_GMON_CNT_FILE`, and `GMON_VERSION`/`GMON_TAG_BB_COUNT`.
- Dependencies/integration: includes `bfd.h` and `gmon_out.h`; writes a `gmon_hdr` followed by tagged count records so offline `gprof` can merge/process them.
- Risks/study notes: raw `fwrite` of native integer/pointer-sized fields makes this format ABI-sensitive; no endian conversion is done here; intended for environments where normal `mcleanup()` output omits basic-block data.

## `sources/binutils-gdb/gprof/bbconv.pl`
- Purpose: Perl converter from textual `bb.out`-style reports to binary `gmon` basic-block records.
- Important symbols/config: writes a new-style header with `pack("A4Ix12", "gmon", 1)`, emits tag `2`, tracks `$blockcount`, and parses header/data lines via regexes.
- Dependencies/integration: acts as tooling around `gprof` input generation rather than core runtime code; output is meant to be consumable by the normal `gprof` reader.
- Risks/study notes: `pack("I")` uses native Perl integer size/endian, so output is host-format dependent; regexes assume a specific textual report format; miscounts are only warned to `STDERR`, not fatal.

## `sources/binutils-gdb/gprof/call_graph.c`
- Purpose: reads/writes dynamic call-graph arc records and turns sampled caller/callee PCs into `Arc` updates.
- Important symbols/config: `cg_tally`, `cg_read_rec`, `cg_write_arcs`; `cg_tally` normalizes child symbols back to a function entry when line-granularity symbols are present.
- Dependencies/integration: depends on `sym_lookup`, `get_symtab`, `arc_add`, `gmon_io_*`, `GMON_TAG_CG_ARC`, and inclusion/exclusion arc filters via `sym_ids.h`.
- Risks/study notes: arcs are discarded if either endpoint PC does not resolve to a symbol; child backtracking assumes function-entry symbols precede line symbols in `Sym_Table`; serialized arc counts are written as 32-bit values.

## `sources/binutils-gdb/gprof/call_graph.h`
- Purpose: small public header for call-graph record ingestion/emission and tallying.
- Important symbols/config: declares `cg_tally`, `cg_read_rec`, `cg_write_arcs`.
- Dependencies/integration: used by call-graph construction and likely higher-level driver code; depends on `bfd_vma` and `FILE` being in scope.
- Risks/study notes: interface is intentionally narrow; all richer graph state lives in `cg_arcs.*` and symbol structures elsewhere.

## `sources/binutils-gdb/gprof/cg_arcs.c`
- Purpose: core call-graph data-structure and analysis engine: arc creation, cycle collapsing, topological ordering, flag/time propagation, and final ranking for printing.
- Important symbols/config: globals `cycle_header`, `num_cycles`, `arcs`, `numarcs`; key routines `arc_lookup`, `arc_add`, `cg_assemble`, plus internal passes `cycle_link`, `cycle_time`, `propagate_flags`, `propagate_time`, comparators `cmp_topo`/`cmp_total`.
- Dependencies/integration: consumes `Sym`/`Arc` graph fields, `cg_dfn` numbering, output state `print_time`, filter lists `syms[INCL_*/EXCL_*]`, and architecture hook `find_call` when `ignore_direct_calls` is active.
- Risks/study notes: `arc_lookup` matches by child address range, not strict symbol identity, so overlapping/nested symbols matter; `cg_assemble` mutates `ncalls` for self-recursion and populates cycle headers as synthetic symbols; correctness depends on symbol table ordering and valid `end_addr` coverage.

## `sources/binutils-gdb/gprof/cg_arcs.h`
- Purpose: defines the `Arc` type and exposes global graph-analysis state.
- Important symbols/config: `struct arc` fields for parent/child links, counts, propagated times, adjacency links, and `has_been_placed`; exports `arc_add`, `arc_lookup`, `cg_assemble`, `arcs`, `numarcs`, `cycle_header`, `num_cycles`.
- Dependencies/integration: central ABI between graph construction, DFS/cycle logic, and printers/orderers.
- Risks/study notes: heavy use of shared mutable fields means call-graph passes are stateful and order-dependent; `has_been_placed` is reused later by ordering heuristics, not just graph assembly.

## `sources/binutils-gdb/gprof/cg_dfn.c`
- Purpose: depth-first numbering and cycle detection for the call graph, forming collapsed SCC-like cycle chains used by later propagation/printing.
- Important symbols/config: `DFN_Stack`, globals `dfn_stack`, `dfn_maxdepth`, `dfn_depth`, `dfn_counter`; main routine `cg_dfn`; helpers `find_cycle`, `pre_visit`, `post_visit`, `is_numbered`, `is_busy`.
- Dependencies/integration: traverses `parent->cg.children` arcs and mutates per-symbol `cg.top_order`, `cg.cyc.head`, and `cg.cyc.next`; consumed directly by `cg_arcs.c`.
- Risks/study notes: recursion depth is mirrored in a manually grown stack structure, but traversal itself is still recursive; cycle handling “gloms” linked members onto a head rather than building a separate SCC object; several failure paths call `done(1)` on structural inconsistencies.

## `sources/binutils-gdb/gprof/cg_dfn.h`
- Purpose: header for DFS numbering constants and entry point.
- Important symbols/config: `DFN_BUSY`, `DFN_NAN`, and `cg_dfn(Sym *root)`.
- Dependencies/integration: small but foundational contract used by `cg_arcs.c`.
- Risks/study notes: numbering scheme is sentinel-based (`0`/`-1`), so any consumer must preserve those meanings.

## `sources/binutils-gdb/gprof/cg_print.c`
- Purpose: renders call-graph reports, index views, and heuristic function/file orderings derived from arc usage.
- Important symbols/config: `print_time`; main outputs `cg_print`, `cg_print_index`, `cg_print_function_ordering`, `cg_print_file_ordering`; internal sort/print helpers for parents, children, cycles, members, and greedy arc-based ordering.
- Dependencies/integration: consumes assembled graph state from `cg_arcs.c`, timing from `hist.h`, naming/path formatting from `utils.h`/`filenames.h`, and external blurb generators `bsd_callg_blurb`/`fsf_callg_blurb`.
- Risks/study notes: many routines sort by relinking live arc/member lists in place; the function-ordering heuristic uses hard-coded thresholds (`90%`, `99%`, top `1.25%`) and mutates `Sym` placement fields; there is an apparent allocation bug near the end of `cg_print_function_ordering` where arrays are reallocated before immediately freed, leaking the original buffers.

## `sources/binutils-gdb/gprof/cg_print.h`
- Purpose: public declarations for call-graph presentation and ordering outputs.
- Important symbols/config: exports `print_time`, `cg_print`, `cg_print_index`, `cg_print_file_ordering`, `cg_print_function_ordering`.
- Dependencies/integration: bridge from analysis code to CLI/report driver code.
- Risks/study notes: header is thin; real semantics depend on prior execution of `cg_assemble` and the mutable global graph/report state accumulated elsewhere.
