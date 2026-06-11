## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/frame-fortran.s`
Purpose: regression for `llvm-symbolizer FRAME` on DWARF emitted from a tiny Fortran function, even though the file/debug paths are intentionally `example.cpp`. Important symbols are `foo_`/`foo`, local/formal `array`, and a stack location encoded as `DW_OP_fbreg -24`; the debug info also carries an array type with explicit bounds. Dependencies are `llvm-mc`, `llvm-symbolizer`, x86 target support, and FileCheck. Integration role is verifying that frame-variable extraction works across compiler/language quirks; the main risk is brittleness from hand-preserved DWARF bytes and misleading source-language/file naming.

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/frame-loclist.s`
Purpose: covers single-location expressions and `.debug_loc` location lists on AArch64, including stack slots, registers, and constant stack values. Important cases are `func00` with an edited `DW_OP_breg29` instead of `DW_OP_fbreg`, `func1`/`func2` with location-list transitions from stack to register, and `func3` where neither `b` nor `x` has a stack location so symbolizer should print unknown offsets. Dependencies are AArch64 object emission, `llvm-symbolizer FRAME`, and DWARF v4-style `.debug_loc`. Integration role is broad coverage of frame-location decoding; risk is that the assembly is hand-edited and tightly coupled to exact DWARF op semantics.

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/frame-noname.s`
Purpose: verifies fallback behavior when `DW_AT_name` is omitted for both subprogram and variable DIEs. Important symbols/config are the commented-out `DW_AT_name` entries in both `.debug_abbrev` and `.debug_info`, causing FileCheck to expect `??` for function and variable names and `?? ?? ??` for frame details. Dependencies are AArch64 emission and symbolizer’s DWARF parser. Integration role is negative-path robustness; risk is that missing-name handling depends on exact DIE layout and fallback conventions.

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/frame-specification.s`
Purpose: tests that symbolizer resolves a concrete subprogram through `DW_AT_specification` and prefers the declaration name `f` instead of the linkage name `_ZN1A1fEv`. Important symbols are class `A`, declaration DIE for `A::f`, definition DIE with `DW_AT_specification`, and local `x` at `DW_OP_fbreg -4`. Dependencies are AArch64 debug info parsing and C++ name/specification handling. Integration role is ensuring symbolized frame output follows source-facing names; risk is regression if lookup stops at the definition DIE and ignores specification indirection.

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/frame-types.s`
Purpose: stress test for frame-variable size/location recovery across many C++ type wrappers on i386. Important symbols are locals `a` through `m`, with DWARF covering base types, pointers, references, rvalue references, pointer-to-member, const/volatile/restrict wrappers, typedefs, arrays, and a user-defined/template-related type; the file also uses DWARF5 forms like `strx1` and `addrx`. Dependencies are x86 `llvm-mc`, DWARF5 parsing, and `FRAME` output formatting. Integration role is validating that symbolizer strips type wrappers and computes correct byte sizes/offsets; risk is that changes in DWARF5 form handling or wrapper unwrapping will shift many expected rows.

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/frame.s`
Purpose: exercises frame reconstruction through inlined AArch64 HWASan-instrumented code with lexical blocks and tagged stack locals. Important symbols are abstract inline functions `h` and `g`, concrete function `f`, locals `a/b/c/d`, `DW_AT_LLVM_tag_offset`, multiple `DW_TAG_inlined_subroutine` DIEs, `.debug_ranges`, and `.debug_loc` entries for inlined parameters. Dependencies are AArch64 codegen conventions, HWASan-style tagged pointers, and symbolizer support for inline stacks plus frame variables. Integration role is high-complexity coverage for mixed inlining and stack tagging; risk is that the test is brittle because many address/range relationships must stay internally consistent.

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/functions.s`
Purpose: tests CLI behavior for function-name rendering modes in `llvm-symbolizer`: default/linkage, `short`, `none`, and the malformed no-`=` spelling. Important symbols are linkage name `_Z3fooi`, short name `foo`, and the RUN lines that distinguish `-f=linkage`, `-f=short`, `-f=none`, and `-f none`. Dependencies are x86 object generation and function-name selection logic. Integration role is CLI contract coverage; risk is mostly option-parsing regressions rather than DWARF decoding.

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/ignore-undefined-symbols.s`
Purpose: ensures symbolization does not surface undefined callees while walking an object’s symbols/debug info. Important symbols are defined global `foo` and undefined `bar`; the test expects only `foo` with the assembly source line. Dependencies are `llvm-mc -g` and symbol-table filtering in `llvm-symbolizer`. Integration role is protecting against false positives from undefined symbol entries; risk is low and centered on symbol iteration policy.

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/lit.local.cfg`
Purpose: local lit configuration for this test directory. Important configuration is `llvm_config.use_lld(required=False)` and conditional insertion of the `lld` feature. Integration role is gating tests like wasm/link-based cases on linker availability. Risk is minimal; only feature-name drift or environment detection changes would affect it.

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/only-empty-ranges.s`
Purpose: regression for line-table lookup when the last line-table range is empty and queries land on or after empty rows. Important symbols/config are the handcrafted `.loc` sequence that creates empty ranges at address `0x3`, plus checks for addresses `0x0`, `0x2`, `0x3`, and `0x4`. Dependencies are x86 DWARF line-table parsing and range selection logic. Integration role is preventing out-of-bounds or wrong-row selection in symbolizer; risk is boundary-condition fragility.

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/pdb/Inputs/test.cpp`
Purpose: source fixture used to build a Windows EXE/PDB for PDB symbolizer tests. Important symbols are namespace/member function `NS::Foo::bar`, free functions `foo` and `private_symbol`, `main`, and the `extern "C"` functions with `__cdecl`, `__stdcall`, `__fastcall`, and `__vectorcall`. Dependencies are CodeView/PDB generation via clang/lld-link. Integration role is providing varied symbol naming and calling-convention coverage; risk is ABI-decoration differences if the generating toolchain changes.

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/pdb/lit.local.cfg`
Purpose: PDB-test gating. Important configuration is `config.unsupported = not config.have_dia_sdk`, which disables the directory unless the DIA SDK is present. Integration role is environment filtering for Windows/PDB-specific tests. Risk is negligible beyond environment detection drift.

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/print_context.c`
Purpose: verifies `llvm-symbolizer --print-source-context-lines=5` prints surrounding source around a resolved location. Important symbols are `inc`, `main`, the copied prebuilt `Inputs/print_context.o`, and the expectation that line 3 is highlighted with nearby context lines 1–5. Dependencies are filesystem setup in RUN lines and location-independent debug info in the object. Integration role is output-format coverage for source-context printing; risk is sensitivity to exact source formatting and line numbering.

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/relativenames.s`
Purpose: tests `--relativenames` path formatting against absolute and basename-only modes using minimal handcrafted DWARF5. Important config is `DW_AT_comp_dir = "/tmp"`, file name `foo/relativenames.s`, and a minimal `.debug_line` program mapping address 0 to line 4. Dependencies are DWARF5 CU and line-table parsing plus path-normalization logic. Integration role is validating filename post-processing, not symbol lookup depth; risk is brittleness in compact DWARF5 encodings.

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/skip-line-zero.s`
Purpose: tests `--skip-line-zero` behavior, including staying within a sequence, skipping multiple line-zero rows, and marking results as approximate in normal, verbose, and JSON output. Important config is the handwritten `.debug_line` with two sequences and multiple `line 0` rows, plus `.debug_ranges` covering `foo` and `main`. Dependencies are x86 line-table parsing, sequence awareness, and output-mode-specific approximate flags. Integration role is precise behavior coverage for ambiguous line rows; risk is regression from changing sequence or approximation rules.

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/space-in-path.s`
Purpose: verifies that object paths containing spaces are parsed correctly from both stdin and `--obj=`. Important symbols are simple function `foo` and the quoted temp filename `"%t space.o"`. Dependencies are x86 object generation with `-g` and command-line/input parser support for quoted paths. Integration role is CLI robustness around path tokenization; risk is shell/quote parsing differences.

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/split-dwarf-base-addr.s`
Purpose: regression for split DWARF v5 address-base handling when symbolizing an inline call site from skeleton + DWO data. Important symbols are `main`, abstract inline `f1`, `DW_FORM_addrx` in the skeleton, `DW_FORM_rnglistx` in `.debug_rnglists.dwo`, and the shared signature tying the skeleton to the DWO CU. Dependencies are split-DWARF lookup, addr-table resolution, and inline stack emission. Integration role is ensuring symbolizer can combine base addresses with DWO ranges correctly; risk is subtle coupling between skeleton and DWO tables.

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/split-dwarf-zero-signature-not-found.s`
Purpose: regression for `.debug_cu_index` hash lookup when querying signature `0` and no matching DWP unit exists. Important config is the two-mode assembly: `MAIN` builds an object with CUs of `dwo_id` 0 and 1, while the DWP-form build omits CU 0 so an empty hash slot also contains zero bits. Dependencies are split-DWARF package lookup and CU-index probing logic. Integration role is crash-prevention and correct “not found” behavior; risk is false matches against empty slots.

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/use-debug-info-line-info.s`
Purpose: ensures symbolizer prefers line info derived from debug info when available, rather than blindly trusting the line table. Important symbols are `foo`, the `line 0` location on the `bar` call, and deliberately invalid file strings (`<invalid>`, empty comp dir) that force the output to `??:0:0`. Dependencies are DWARF CU/subprogram parsing, location handling, and line-source precedence rules. Integration role is guarding a subtle policy choice; risk is mixed-source precedence regressions.

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/wasm-basic.s`
Purpose: tests symbolization of wasm object section offsets and linked wasm file offsets, including bytes that belong to function size/local-declaration encodings rather than executable instructions. Important symbols are `foo` and `bar`, the `.functype` directives, and the note that linked-file offsets are shifted by code section start `0x41`. Dependencies are wasm target support, `wasm-ld`, GNU output mode, and wasm address interpretation. Integration role is wasm-specific mapping coverage; risk is confusion between section-relative and file-relative addressing.

## `sources/llvm-project/llvm/test/tools/llvm-tli-checker/ifuncs.yaml`
Purpose: verifies `llvm-tli-checker` recognizes GNU ifunc exports as satisfying TargetLibraryInfo availability. Important symbols/config are a FreeBSD ELF DSO, dynamic symbol `stpncpy` with type `STT_GNU_IFUNC`, and a `.rela.plt` `R_X86_64_JUMP_SLOT` relocation. Dependencies are `yaml2obj` and ifunc-aware symbol scanning in `llvm-tli-checker`. Integration role is ABI/tooling coverage for non-`STT_FUNC` callable symbols; risk is undercounting if ifuncs are treated as unsupported symbol kinds.

## `sources/llvm-project/llvm/test/tools/llvm-tli-checker/multi-file.yaml`
Purpose: tests multi-input handling in `llvm-tli-checker` across direct file lists, `--libdir`, response files, and archives, plus per-input summaries with `--separate`. Important symbols are `abs` and `calloc` as TLI-known/available, and `_ZdaPvj` as SDK-only. Dependencies are `yaml2obj`, `llvm-ar`, CLI path expansion, response-file parsing, and archive iteration. Integration role is I/O and reporting coverage more than symbol semantics; risk is output-count brittleness and archive-summary behavior changes.

## `sources/llvm-project/llvm/test/tools/llvm-tli-checker/ps4-tli-check.yaml`
Purpose: large synthetic SDK surface for PS4/PS5 TLI validation, discrepancy reporting, summary counts, and `--dump-tli`. Important configuration is parameterized generation of either `_ZdaPv` or `_ZdaPvj`, `ET_REL` vs `ET_DYN`, and many exported libc/libc++ symbols; undefined `memcpy_chk` demonstrates ignored undefineds. Dependencies are `yaml2obj` and stable TLI availability tables for the target triples. Integration role is broad coverage of checker accounting/reporting; risk is high brittleness because exact symbol counts are asserted.

## `sources/llvm-project/llvm/test/tools/llvm-xray/AArch64/Inputs/elf64-pic.yaml`
Purpose: PIC ELF fixture for XRay on AArch64. Important sections are `.rela.dyn`, `xray_instr_map`, and `xray_fn_idx`; important symbols are `_Z3foov`, `_Z3barv`, and `_Z3jarv`, with relocations binding instrumentation entries to `.text` in a shared-object layout. Dependencies are ELF relocation handling and XRay section parsing. Integration role is binary-input coverage for PIC/shared-library instrumentation maps; risk is that relocation/table offsets are opaque and tightly coupled.

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/Inputs/graph-diff-A.yaml`
Purpose: baseline XRay trace input for graph-diff style comparisons. Important config is a simple header with `cycle-frequency: 1` and one balanced enter/exit pair for func-ids `1..9` and `11`, with increasing durations. Dependencies are XRay YAML trace readers and any external instrmap/name resolution. Integration role is providing a stable “A” dataset; risk is low and limited to exact TSC deltas.

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/Inputs/graph-diff-B.yaml`
Purpose: alternate XRay trace used against graph-diff-A to expose duration changes and a function-set difference. Important differences are altered latencies per func-id and `10` appearing where A has `11`. Dependencies are the same XRay YAML reader/comparison tooling. Integration role is a contrasting dataset for diff tests; risk is only that expected diffs are trace-shape dependent.

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/Inputs/simple-instrmap.yaml`
Purpose: common synthetic instrumentation map for many XRay tests. Important symbols/config are ids `1..11`, fake `address`/`function` values, `function-enter` and `function-exit` kinds, and `always-instrument: true`. Dependencies are XRay tools that need id-to-function metadata but not real code addresses. Integration role is shared test scaffolding; risk is none beyond consumers assuming these addresses are meaningful.

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/Inputs/simple-xray-instrmap.yaml`
Purpose: more realistic XRay instrumentation-map fixture with concrete 64-bit addresses and tail-exit records. Important symbols are ids `1..3` and kinds `function-enter`, `tail-exit`, and `function-exit`. Dependencies are XRay readers that care about true tail-exit encoding. Integration role is specialized scaffolding for tail-call-aware tooling; risk is that it is partial and only covers three ids.

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/account-deduce-tail-call.yaml`
Purpose: tests `llvm-xray account -d` sibling/tail-call deduction when an exit record is missing for a caller. Important behavior is the synthetic call trace `1 -> 2 -> 3`, then exit `3`, then exit `1`, with expected accounted latencies for all three ids. Dependencies are the simple instrmap and accounting logic with deduction enabled. Integration role is validating nontrivial stack repair; risk is acknowledged approximation because func 2’s time is inferred, not directly observed.

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/account-exit-mismatch-empty-stack-error.yaml`
Purpose: error-path test for an exit record seen on an empty thread stack. Important configuration is a single exit record and dual RUN modes: default failure and `-k` keep-going. Dependencies are diagnostic formatting and account-tool error handling. Integration role is graceful handling of fork-like or truncated traces; risk is only output-text churn.

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/account-exit-mismatch-non-empty-stack-error.yaml`
Purpose: error-path test where an exit record mismatches the current non-empty stack under deduction mode. Important behavior is stack printing with `#1 @(1)` and the distinction between fatal default mode and `-k`. Dependencies are the same accounting engine plus sibling-call deduction. Integration role is ensuring mismatches are reported with stack context; risk is stable wording/format assumptions.

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/account-keep-going.yaml`
Purpose: verifies `llvm-xray account -k` skips bad records and still reports valid accounted calls. Important trace shape is nested `1 -> 2 -> 3`, valid exit for `3`, then spurious exit for `1`, which leaves only func-id `3` in the final summary. Dependencies are keep-going mode and the simple instrmap. Integration role is partial-recovery coverage; risk is intentional data loss semantics being changed.

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/account-recursive-calls-only-tail-call-deduction.yaml`
Purpose: tests interaction between sibling-call deduction and `--recursive-calls-only`. Important behavior is that func-id `2` gets a deduced call but is not recursive, so the recursive-only output is empty even though `-d` finds more calls in the full view. Dependencies are deduction mode, post-filtering, and the simple instrmap. Integration role is semantics coverage for filtering after repaired traces; risk is confusion between “multiple calls” and “recursive calls.”

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/account-recursive-calls-only.yaml`
Purpose: tests `--recursive-calls-only` on a trace where func-id `3` truly recurses. Important config is `cycle-frequency: 2601000000`, so results are checked in seconds, and the trace includes both non-recursive and recursive invocations across ids 1–3. Dependencies are recursion detection and latency aggregation. Integration role is making sure only recursive frames survive the filter; risk is floating-point formatting sensitivity.

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/account-simple-case.yaml`
Purpose: smoke test for one balanced call in `llvm-xray account`. Important data is a single enter/exit pair for func-id `1` and generic latency-summary formatting checks. Dependencies are YAML trace parsing and minimal aggregation. Integration role is basic end-to-end sanity coverage; risk is very low.

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/account-simple-sorting.yaml`
Purpose: validates sort keys and sort directions in `llvm-xray account`. Important config is two function ids with different counts and latencies, plus CLI coverage for `-s count|min|max|sum` and `-r dsc`. Dependencies are aggregation, sorting, and stable summary rendering. Integration role is output-order correctness; risk is tie-break behavior if sorting implementation changes.

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/convert-roundtrip.yaml`
Purpose: tests XRay trace format conversion from YAML to raw and back. Important behavior is that the reconstructed YAML includes derived `function: '1'` and empty `data: ''` fields while preserving the header. Dependencies are `llvm-xray convert` in both directions. Integration role is serialization compatibility coverage; risk is strict textual dependence on emitter formatting/schema.

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/graph-color-simple-case.yaml`
Purpose: tests graph DOT output with metric-based coloring on edges and vertices. Important config is a root calling many leaf ids with steadily increasing durations; `-e sum -c sum` colors edges and `-v sum -b sum` colors record-shaped vertex labels. Dependencies are graph generation, metric normalization, and color mapping. Integration role is visualization-output coverage; risk is high brittleness because exact color hex values are asserted.

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/graph-deduce-tail-call.yaml`
Purpose: graph-mode analogue of sibling-call deduction. Important behavior is that the missing exit for func-id `2` still yields a three-edge chain `F0 -> F1 -> F2 -> F3`, with either empty labels, counts, or inferred timing labels depending on `-e`. Dependencies are deduction mode and graph aggregation. Integration role is validating repaired call graphs, not just repaired latency tables; risk is the same approximation caveat as the accounting test.

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/graph-simple-case.yaml`
Purpose: minimal graph-output smoke test for empty, count, and time edge labels. Important data is a single balanced call and a real `cycle-frequency`, producing a very small scientific-notation time. Dependencies are graph generation and edge-label formatting. Integration role is end-to-end sanity coverage for DOT output; risk is formatting drift.

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/graph-zero-latency-calls.yaml`
Purpose: ensures zero-duration nested calls are retained in graph output. Important trace shape is func-id `2` entering and exiting at the same TSC inside func-id `1`. Dependencies are graph aggregation that must not discard zero-latency edges. Integration role is preserving structural call information even when timing is zero; risk is accidental filtering of zero-valued metrics.

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/stack-empty-case.yaml`
Purpose: tests `llvm-xray stack` behavior on an effectively empty trace. Important behavior is emitting the explicit error that no instrumented calls were accounted. Dependencies are stack-analysis startup/empty-input checks. Integration role is negative-path handling for empty traces; risk is minimal.

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/stack-keep-going.yaml`
Purpose: tests stack reconstruction with and without `-k` when the trace begins with an unmatched exit. Important behavior is default failure, keep-going warning, and a final `Unique Stacks: 2`, with the note that a shorter stack can still count separately from its longer prefix. Dependencies are stack builder error recovery and stack canonicalization. Integration role is robustness coverage for corrupted traces; risk is diagnostic wording and prefix-stack semantics.

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/stack-multithread.yaml`
Purpose: exercises per-thread and aggregate stack summaries over three threads with different call shapes. Important configuration is `--per-thread-stacks` vs `--aggregate-threads`, with checks for leaf-sum and leaf-count orderings across stacks like `#1 -> #2 -> #3`, `#2 -> #3`, and recursive `#1 -> #1`. Dependencies are thread partitioning, aggregation, and ranking logic. Integration role is multithreaded stack-analysis coverage; risk is output ordering/counting drift.

## `sources/llvm-project/llvm/test/tools/llvm-xray/X86/stack-simple-case.yaml`
Purpose: smoke test for stack analysis on a single balanced call. Important output is simply `Unique Stacks: 1`. Dependencies are basic trace parsing and stack folding. Integration role is the simplest positive-path stack regression. Risk is negligible.

## `sources/llvm-project/llvm/test/tools/lto/lit.local.cfg`
Purpose: local test gating for `tools/lto`. Important configuration requires both `ld64_plugin` and X86 support, and disables ASan leak detection because system `ld64` is known not to be leak-free. Integration role is environment conditioning for Darwin LTO tests. Risk is small and mostly tied to feature naming or sanitizer config changes.

## `sources/llvm-project/llvm/test/tools/lto/no-bitcode.s`
Purpose: negative robustness test ensuring `libLTO.dylib`/`ld64` do not assert when given an archive containing a non-bitcode AArch64 object. Important configuration is the RUN-only flow: assemble an empty object, archive it, then link it into an x86_64 macOS dylib via `-lto_library %llvmshlibdir/libLTO.dylib`. Dependencies are Darwin `ld64`, `libLTO.dylib`, `llvm-ar`, and AArch64 target support. Integration role is crash-resistance coverage for invalid inputs; risk is that there is no FileCheck, so only hard failures are observable.
