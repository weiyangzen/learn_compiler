## `sources/bpf-next/tools/memory-model/scripts/checkghlitmus.sh`
Purpose: incremental LKMM/hardware litmus-history runner against the external `paulmckrcu/litmus` repo. It sources `parseargs.sh` and `hwfnseg.sh`, clones/updates directory structure, computes previously judged tests vs current eligible C litmus tests (`mselect7 -arch C`, `grep '^ \* Result:'`, `grep -L "^P${LKMM_PROCS}"`), runs missing cases via `runlitmushist.sh`, then re-judges all short-result tests with `judgelitmus.sh`. Integration role: high-level “sync GitHub litmus corpus and fill in missing outputs” entrypoint. Risks/study notes: relies on shell-generated command streams (`sed ... | sh`), external tools (`git`, `mselect7`, `grep`, herd toolchain), and assumes `.out` contents encode process-count lines and stable `Observation`/`Result:` formats.

## `sources/bpf-next/tools/memory-model/scripts/checklitmus.sh`
Thin wrapper that runs a single litmus test then judges it: `runlitmus.sh $1` followed by `judgelitmus.sh $1`. Integration role: simplest per-test execution path used by higher-level scripts. Risk: no quoting around `$1`, so paths with spaces/shell metacharacters are unsafe.

## `sources/bpf-next/tools/memory-model/scripts/checklitmushist.sh`
Purpose: rerun previously recorded litmus-history outputs matching current filters and compare new vs old results. It creates a temporary results tree, selects already-run `.litmus.out` files from `LKMM_DESTDIR`, filters by `LKMM_PROCS`, temporarily redirects `LKMM_DESTDIR` so `runlitmushist.sh` writes fresh outputs, copies them back as `.out.new`, then invokes `cmplitmushist.sh`. Integration role: regression checker for result-history drift. Risks: duplicated `grep -L "^P${LKMM_PROCS}"` filtering is subtle, path canonicalization for `ddir` is hand-rolled, and copy/compare logic assumes the old tree layout exactly mirrors `litmus/`.

## `sources/bpf-next/tools/memory-model/scripts/checktheselitmus.sh`
Batch wrapper over `checklitmus.sh` after common argument parsing. It accumulates a failure bit across arguments and emits either `^^^ VERIFICATION MISMATCHES` or a success summary. Integration role: explicit list runner for selected tests. Risk: again, unquoted `$i` in command invocation.

## `sources/bpf-next/tools/memory-model/scripts/cmplitmushist.sh`
Core comparator for historical `.out` vs `.out.new` files. `comparetest()` classifies differences into unknown macro, timeout, exact match, matching `Observation` line, missing `Observation`, matching qualitative result, or changed result; counters are summarized on stderr and only changed results fail the script. Integration role: semantic diff layer that intentionally ignores timing/pagefault noise and partially tolerates equivalent outputs. Risks/study notes: generated shell via `sed` and sourcing temp scripts is brittle; comparison semantics depend heavily on exact output strings like `Observation`, timeout status `124`, and macro error text.

## `sources/bpf-next/tools/memory-model/scripts/hwfnseg.sh`
Tiny helper that derives filename suffix `hwfnseg` from `LKMM_HW_MAP_FILE`, empty for LKMM and `.$LKMM_HW_MAP_FILE` for hardware runs. Integration role: shared naming convention glue for `.litmus.<hw>.out`. Risk is minimal; behavior is purely environment-driven.

## `sources/bpf-next/tools/memory-model/scripts/initlitmushist.sh`
Bootstrap script for populating the litmus-history output set. It clones the external `litmus` repo if needed, mirrors any new directories into `LKMM_DESTDIR`, selects C litmus tests under the process-count cap, and feeds them to `runlitmushist.sh`; long comment block documents runtime scaling. Integration role: initial corpus seeding before incremental/new/check flows. Risks: external network dependency, directory creation via `sed | sh`, and historical tests may fail permanently due to removed primitives.

## `sources/bpf-next/tools/memory-model/scripts/judgelitmus.sh`
Primary verifier for one `.litmus` output file. It resolves the expected output file name based on `LKMM_HW_MAP_FILE`, extracts predicted outcome from `* Result:` or falls back to LKMM `Observation` for hardware mode, cross-checks data-race markers, classifies timeout/unknown macro/verification-error cases, then validates `Observation` against expected `DEADLOCK`/`Never`/`Sometimes`/`Always` semantics with some forgiven cases for hardware and modeled data races. Integration role: semantic oracle for all higher-level runners. Risks/study notes: output parsing is regex-fragile, hardware mode deliberately weakens strictness, and it mutates `.out` files by appending `!!!`/`---` annotations.

## `sources/bpf-next/tools/memory-model/scripts/newlitmushist.sh`
Incremental history updater that runs only new or modified litmus tests. It discovers already-run outputs, computes current eligible tests, finds brand-new tests via `sort ... | uniq -u`, separately detects source files newer than `.out`, merges both lists, then runs `runlitmushist.sh`. Integration role: cheaper alternative to full reinit. Risk: deletion is explicitly unsupported, and newer-than checks depend on filesystem mtimes.

## `sources/bpf-next/tools/memory-model/scripts/parseargs.sh`
Shared environment/CLI parser for LKMM scripts. `initparam()` lazily initializes/export defaults (`LKMM_DESTDIR`, `LKMM_HERD_OPTIONS`, `LKMM_HW_MAP_FILE`, `LKMM_JOBS`, `LKMM_PROCS`, `LKMM_TIMEOUT`), `checkarg()` validates argument presence/regex constraints, and the main loop populates environment plus derived `LKMM_TIMEOUT_CMD`. Integration role: central contract for all memory-model shell drivers. Risks: temp-file sourcing to set defaults is unusual, argument validation is regex-based rather than structural, and many consumers assume these exports exist.

## `sources/bpf-next/tools/memory-model/scripts/runlitmus.sh`
Single-test executor for LKMM or translated hardware runs. LKMM path writes herd options and executes `herd7` under `/usr/bin/time` and optional `timeout`; hardware path requires an existing/simple test, generates a mapping/theme (`gen_theme7`, `jingle7`), emits translated assembly litmus, and runs herd7 with `-unroll 0`. Integration role: low-level execution engine under `checklitmus` and history scripts. Risks: behavior changes if `LKMM_HW_MAP_FILE` is set and `.out` already exists, simple-test filtering intentionally skips locking/RCU/SRCU cases, and output naming/side effects are environment-sensitive.

## `sources/bpf-next/tools/memory-model/scripts/runlitmushist.sh`
Parallel history runner reading litmus paths from stdin. It sources `hwfnseg.sh`, generates per-CPU shell workers containing `runtest()`, sorts tests by process count extracted from `^P[0-9]+(`, distributes them round-robin across `LKMM_JOBS`, waits, concatenates outputs, and emits a summary if any worker printed `!!!`. Integration role: throughput-oriented batch scheduler for history generation. Risks/study notes: requires bash (`for ((...))`), uses multiple code-generation stages (`awk | sh`), and failure detection is text-based rather than exit-code structured.

## `sources/bpf-next/tools/memory-model/scripts/simpletest.sh`
Classifier that rejects litmus tests containing locking, RCU, or SRCU primitives by grepping against a composed regex. Integration role: gate for hardware translation paths that only support “simple” tests. Risk: regex is heuristic, so unsupported constructs outside this list can slip through and supported-but-matching text could be falsely excluded.

## `sources/bpf-next/tools/mm/Makefile`
Build/install recipe for `tools/mm` utilities. It defines `BUILD_TARGETS=page-types slabinfo page_owner_sort thp_swap_allocator_test`, links them against `../lib/api/libapi.a`, uses simple `%: %.c` compilation, and installs binaries plus `thpmaps` into `$(sbindir)`. Integration role: local userspace tooling build entry for MM diagnostics. Risk: very simple dependency model; per-target custom flags or generated sources are not handled here.

## `sources/bpf-next/tools/mm/page-types.c`
Large userspace inspector for page flags, pagemap, cgroup ownership, mapcount, page-idle state, and hwpoison controls. Important symbols: pagemap ABI bit macros (`PM_*`), overloaded/internal KPF bits, option globals, `expand_overloaded_flags()`, `walk_pfn()/walk_vma()/walk_page_cache()`, parsers for addr/bit/cgroup filters, and output helpers for raw/ranged/summary modes. Dependencies: `/proc/kpageflags`, `/proc/kpagecount`, `/proc/kpagecgroup`, `/proc/<pid>/{maps,pagemap}`, `debugfs__mount()` from `api/fs/fs.h`, `mincore/madvise/mmap`, kernel UAPI headers. Risks/study notes: extremely ABI-sensitive to kernel pagemap/kpageflags formats, many operations need privilege, file-cache walking uses SIGBUS recovery and subtle pointer arithmetic, and overloaded-flag interpretation intentionally differs between raw and normal mode.

## `sources/bpf-next/tools/mm/page_owner_sort.c`
Post-processor for `/sys/kernel/debug/page_owner` dumps that can filter, cull duplicates, and sort by several criteria. Core pieces: `block_list` aggregation records, regex-based field extractors (`order`, `pid`, `tgid`, `comm`, `ts_nsec`), filter state `fc`, sort state `sc`, `compare_cull_condition()`, `compare_sort_condition()`, and merge-after-sort deduplication. Integration role: offline analysis tool that converts verbose page_owner traces into grouped reports. Risks: many integer comparators return simple subtraction (overflow-prone), `max_size = st.st_size / 100` is a heuristic capacity guess, memory ownership is only partially cleaned up, and correctness depends on page_owner text format stability.

## `sources/bpf-next/tools/mm/show_page_info.py`
`drgn` script that prints detailed page state for a PID and virtual address. Important functions: `format_page_data()` raw hex dump of `struct page`, `get_memcg_info()` decoding `memcg_data`/objcg/slabobj_ext tagging, and `show_page_state()` which reports PFN/phys/virt/refcount/mapcount/index/mapping/VMA plus compound/slab classification. Dependencies: `drgn`, `drgn.helpers.linux.*`, kernel symbols/constants exposed through the live kernel debug context. Risks/study notes: tightly coupled to current kernel internal layout (`memcg_data`, `__folio_index`, compound helpers), error handling is best-effort, and the script assumes a global `prog` object provided by drgn.

## `sources/bpf-next/tools/mm/slabinfo-gnuplot.sh`
Shell helper to preprocess `slabinfo -X` samples and emit gnuplot PNGs. It supports three modes: preprocess raw stats into `*-slabs-by-loss`, `*-slabs-by-size`, and `*-totals`; plot totals from preprocessed files; or plot slab stats from preprocessed files. Integration role: visualization companion for `slabinfo.c` extended totals output. Risks: heavy use of backticks and unquoted command substitutions, option parsing uses optional getopts arguments awkwardly, and generated plots assume specific `slabinfo -X` text sections/columns.

## `sources/bpf-next/tools/mm/slabinfo.c`
Comprehensive SLUB sysfs/debugfs inspection and control tool. Important areas: slab/alias models, sysfs readers/writers (`get_obj`, `set_obj`, `read_slab_dir`), presentation/reporting (`slabcache`, `report`, `totals`, `xtotals`), debug-option toggling (`slab_debug`), and manual O(n²) sorting for slabs and aliases. Dependencies: `/sys/kernel/slab` or `/sys/slab`, optional `/sys/kernel/debug/slab/...`, regex filtering, write access for validate/shrink/debug toggles. Risks/study notes: strongly tied to SLUB sysfs file names and formats, some mutations require empty slabs and emit partial failures, sorting is simplistic, and global mutable state makes flow dense but traceable.

## `sources/bpf-next/tools/mm/thp_swap_allocator_test.c`
Stress test for 64KB THP swap-slot allocation behavior. It allocates aligned memory for mTHP and optionally small folios, uses `MADV_HUGEPAGE`/`MADV_NOHUGEPAGE`, repeatedly performs randomized swap-in and `MADV_DONTNEED`, pages regions out with `MADV_PAGEOUT`, and reads kernel THP swap statistics from sysfs to print fallback percentages. Integration role: userspace reproducer/measurement tool for anonymous THP swapout fallback. Risks: assumes a very specific THP/swap configuration, no seeding of `rand()` makes patterns deterministic across runs, and division by zero is possible if both swapout counters do not change.

## `sources/bpf-next/tools/net/sunrpc/extract.sh`
Tiny RFC extractor: filters input lines beginning with `///` and strips the marker to recover an RPC `.x` specification. Integration role: converts RFC-embedded protocol fragments into XDR input for tooling. Risk: format-specific; only works for RFCs using this exact comment convention.

## `sources/bpf-next/tools/net/sunrpc/xdrgen/__init__.py`
Package marker so Sphinx can document the directory. No runtime logic; integration role is packaging/documentation only.

## `sources/bpf-next/tools/net/sunrpc/xdrgen/generators/__init__.py`
Base generator utilities and abstract interfaces for xdrgen. Key symbols: `create_jinja2_environment()` choosing template roots and injecting globals from `xdr_ast`/`xdr_parse`, `get_jinja2_template()`, naming helpers (`find_xdr_program_name`, `header_guard_infix`, `kernel_c_type`), plus abstract `Boilerplate` and `SourceGenerator` APIs. Integration role: common substrate shared by all concrete generator modules. Risk: only `"C"` is supported; unsupported languages fail at runtime.

## `sources/bpf-next/tools/net/sunrpc/xdrgen/generators/constant.py`
Concrete generator for XDR constants. It loads the `constants` template environment and implements only `emit_definition()` to render `definition.j2` with constant name/value. Integration role: header-definition emission path only. Study note: constants do not participate in decoder/encoder generation here.

## `sources/bpf-next/tools/net/sunrpc/xdrgen/generators/enum.py`
Generator for XDR enums across declarations, definitions, decoders, encoders, and maxsize macros. Important configuration comes from global AST/parser state: `public_apis` gates declaration emission, `big_endian` selects alternate templates, `get_xdr_enum_validation()` controls decoder validation logic, and `get_header_name()` names maxsize macros. Integration role: enum-specific codegen layer. Risk: behavior depends on mutable global directive state populated during AST transform.

## `sources/bpf-next/tools/net/sunrpc/xdrgen/generators/header_bottom.py`
Boilerplate generator for closing header guards in declaration/definition outputs. It renders the same logical infix via `header_guard_infix(filename)` and leaves source generation empty. Integration role: paired footer with `header_top.py`. Study note: imports `os.path`/`time` are unused here.

## `sources/bpf-next/tools/net/sunrpc/xdrgen/generators/header_top.py`
Boilerplate generator for opening header guards and file metadata comments. It renders declaration/definition header templates with the source filename and filesystem mtime. Integration role: common preamble for generated headers. Risk: output is intentionally non-reproducible because it embeds `os.path.getmtime()`/`time.ctime()`.

## `sources/bpf-next/tools/net/sunrpc/xdrgen/generators/passthru.py`
Generator for verbatim passthrough lines from XDR input. `emit_definition()` and `emit_decoder()` both render raw content using different templates; there is no encoder path. Integration role: preserves custom source/header fragments in generated output. Risk: passthrough content bypasses structural safety and can inject arbitrary code.

## `sources/bpf-next/tools/net/sunrpc/xdrgen/generators/pointer.py`
Generator for XDR “pointer” types, represented as self-referential optional-data structs. It dispatches field-by-field across declaration/definition/decoder/encoder/maxsize emission for basic, opaque, string, array, and optional-data members, using templates keyed by each field’s `template` and type metadata. Integration role: one of the main structured type emitters used by headers and source subcommands. Risks/study notes: many `isinstance` branches duplicate logic with `struct.py`, and generation intentionally skips the final self-pointer sentinel field (`fields[0:-1]`).

## `sources/bpf-next/tools/net/sunrpc/xdrgen/generators/program.py`
Generator for RPC program procedure constants and wrapper encode/decode declarations. It emits per-version procedure-number macros, deduplicated argument/result declaration helpers, peer-specific decoder/encoder helpers, and a max-argument-size macro using `max_widths`. Integration role: RPC-layer bridge between pure XDR types and client/server call framing. Risk: excluded procedures are filtered by global `excluded_apis`, and maxsize logic silently skips unknown argument widths.

## `sources/bpf-next/tools/net/sunrpc/xdrgen/generators/source_top.py`
Source-file preamble generator. It computes a program name from AST/directives, selects a peer-specific template (`server.j2` or `client.j2`), and emits source boilerplate with filename and mtime. Integration role: common preamble for generated C source. Risk: same reproducibility issue as header_top.

## `sources/bpf-next/tools/net/sunrpc/xdrgen/generators/struct.py`
Generator for XDR structs, parallel to `pointer.py` but using all fields. Important functions emit declarations, field definitions, decoders, encoders, and maxsize macros based on field subclasses and Jinja templates. Integration role: central structured-record codegen path. Risk/study note: heavily repetitive branching means new field kinds must be added in several places consistently.

## `sources/bpf-next/tools/net/sunrpc/xdrgen/generators/typedef.py`
Generator for typedef aliases around underlying declaration forms. It supports declarations/definitions/decoders/encoders/maxsize across basic, string, opaque, arrays, and rejects unsupported optional-data typedefs or invalid void usage. Integration role: turns typedef AST nodes into emitted aliases and helpers. Risk: optional-data typedefs are a hard runtime `NotImplementedError`.

## `sources/bpf-next/tools/net/sunrpc/xdrgen/generators/union.py`
Generator for XDR unions with special handling for boolean discriminants and big-endian discriminants. It emits union struct layouts, switch/case or if-based decoders/encoders, default arms, and maxsize macros; string arms are normalized to `char *`. Integration role: most control-flow-heavy type generator in xdrgen. Risks/study notes: union width logic assumes at least one arm width path and boolean unions use a completely different template flow, so template consistency matters.

## `sources/bpf-next/tools/net/sunrpc/xdrgen/subcmds/__init__.py`
Package marker for subcommands so documentation/tools recognize the directory. No execution logic.

## `sources/bpf-next/tools/net/sunrpc/xdrgen/subcmds/declarations.py`
CLI subcommand that parses an XDR spec and emits declaration headers. Flow: configure annotation, parse with `xdr_parser()` and custom error handler, transform to AST, emit header top, walk definitions choosing a generator by node type, then emit header bottom. Integration role: one of the main user-facing frontends. Risk: generator selection is manual `isinstance` dispatch, so new AST node types need explicit wiring.

## `sources/bpf-next/tools/net/sunrpc/xdrgen/subcmds/definitions.py`
CLI subcommand emitting header definitions and maxsize macros. It extends the declarations flow by handling constants and passthrough definitions, then calling `emit_header_maxsize()` after type definitions. Integration role: builds the concrete generated header contents consumed by kernel/user code. Risk: constant/passthru coverage exists only here, so frontends are intentionally asymmetric.

## `sources/bpf-next/tools/net/sunrpc/xdrgen/subcmds/lint.py`
Minimal parse/transform validator for XDR specs. It runs the same parser and AST transform as generation commands but emits nothing, returning nonzero on syntax or semantic errors. Integration role: cheap validation mode for specs and CI. Study note: logging level is DEBUG here, unlike the generation subcommands.

## `sources/bpf-next/tools/net/sunrpc/xdrgen/subcmds/source.py`
CLI subcommand emitting client or server C source. It parses/transforms once, then for `server` emits passthrough+decoders followed by encoders; for `client` it emits passthrough+encoders followed by decoders, using `set_xdr_enum_validation()` to control enum decoder checks. Integration role: source counterpart to declaration/definition header generators. Risk: peer support is hardcoded to `server`/`client`, and client-side TODO notes missing PROC macros.

## `sources/bpf-next/tools/net/sunrpc/xdrgen/xdr_ast.py`
Core AST and semantic-width model for xdrgen. Important content: global mutable directive/type registries (`big_endian`, `excluded_apis`, `header_name`, `public_apis`, `structs`, `pass_by_reference`, `constants`, `symbolic_widths`, `max_widths`), dataclass AST nodes for every XDR construct, width computation methods, `ParseToAst` transformer, and passthrough merging in `transform_parse_tree()`. Integration role: semantic backbone feeding every generator and parser frontend. Risks/study notes: globals are process-wide and not reset per parse, union `symbolic_width()` can reference `width` before assignment if there are no arms/default, and many later behaviors depend on side effects performed in `__post_init__`.

## `sources/bpf-next/tools/net/sunrpc/xdrgen/xdr_parse.py`
Shared parsing/error-reporting layer built on Lark. Key configuration toggles are global `annotate` and `enum_validation`; `make_error_handler()` formats precise parse errors with expected tokens/caret display, `handle_transform_error()` formats semantic/transform errors, and `xdr_parser()` loads `grammars/xdr.lark` with strict LALR/contextual settings. Integration role: single parser entrypoint used by all subcommands and generators via globals. Risk: global flags make parser behavior stateful across multiple invocations in one process.

## `sources/bpf-next/tools/net/ynl/Makefile`
Top-level build/install orchestrator for YNL C/Python tooling. It recurses into `lib`, `generated`, `ynltool`, and `tests`, archives `libynl.a` from `lib/ynl.o` plus generated `*-user.o`, installs headers/library/tool/Python package, and exposes `lint`, `schema_check`, and `run_tests` convenience targets. Integration role: umbrella build for YAML netlink spec consumers. Risk: build assumes `pip`, `yamllint`, and spec layout under `Documentation/netlink/specs`; `ar` composition depends on generated objects existing.

## `sources/bpf-next/tools/net/ynl/generated/Makefile`
Generator/build rules for per-spec YNL C artifacts and documentation. Important config: `TOOL=../pyynl/ynl_gen_c.py`, `TOOL_RST=../pyynl/ynl_gen_rst.py`, spec discovery from `Documentation/netlink/specs`, unsupported spec exclusion (`conntrack nftables`), and per-spec override `YNL_GEN_ARG_ethtool`. Integration role: transforms YAML schemas into user headers/sources/objects/docs and installable assets. Risks: generation set changes automatically with spec directory contents, and the install target copies all generated/public specs without finer dependency tracking.

## `sources/bpf-next/tools/net/ynl/lib/Makefile`
Simple static-library Makefile for the hand-written YNL C library. It compiles all `*.c` with `-MMD`, archives `ynl.a`, and supports optional ASan/leak sanitizer via `DEBUG=1`. Integration role: base runtime used by generated code and top-level `libynl.a`. Risk is low; dependency handling is conventional.

## `sources/bpf-next/tools/net/ynl/lib/ynl-priv.h`
Internal YNL C runtime header for netlink message construction/parsing and generated-code glue. Important symbols: policy/parse enums and structs (`ynl_policy_attr`, `ynl_policy_nest`, `ynl_parse_arg`), dump/notification list layouts, request/dump state structs, many inline netlink header/attribute accessors/builders, overflow guard via `nlmsg_pid` reuse, and signed/unsigned attr getters/setters including variable-width `uint/sint`. Integration role: ABI-like internal contract between hand-written YNL runtime and generated `*-user.c` code. Risks/study notes: depends on netlink struct definitions from external headers, uses `nlmsg_pid` as a scratch buffer-length field before send, alignment/pointer arithmetic must stay exact, and validators/parsers assume attribute-length correctness before typed access.
