## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/private/tmp/remarks/basic1.macho.remarks.arm64.opt.yaml`
Optimization-remark fixture for `basic1.c` on `arm64`: it records one missed inline (`foo` unavailable), zero stack bytes, and a one-instruction `main` ending in `TCRETURNdi`. It feeds dsymutil remark-linking tests; the key risk is brittle dependence on exact pass names, debug locations, and ARM64 opcode spelling.

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/private/tmp/remarks/basic2.macho.remarks.arm64.opt.yaml`
Richer ARM64 remarks fixture covering multiple functions and passes: missed inline for `bar`, successful inline of `inc` into `foo`, two `gvn` `LoadClobbered` misses, stack sizes, and detailed instruction mix/counts. It models how dsymutil preserves per-function remarks; study the `Passed` vs `Missed` schema and the architecture-specific opcode inventory.

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/private/tmp/remarks/basic3.macho.remarks.arm64.opt.yaml`
ARM64 remark input with branching structure: `unused2` and `bar` miss inlining `foo`, `inc` is inlined into `bar`, and instruction-mix entries are split across `entry`, `if.then`, and `if.end` blocks. Its integration value is testing block-granular remark attachment; risk comes from line/column and block-name exactness.

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/private/tmp/remarks/fat.macho.remarks.x86_64.opt.yaml`
x86_64 optimization remarks for a trivial `main`, containing only stack size plus instruction mix/count. It is one slice of a fat-binary remark test, so the important dependency is agreement with the paired source and the sibling `x86_64h` slice.

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/private/tmp/remarks/fat.macho.remarks.x86_64h.opt.yaml`
Same role as the `x86_64` file but for `x86_64h`; the visible payload is intentionally identical. It helps verify that dsymutil can handle multiple CPU-subtype remark sections without semantic drift.

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/proxy-relink.dylib.dSYM/Contents/Resources/Relocations/aarch64/proxy-relink.dylib.yml`
Relocation map for an `arm64-apple-darwin` dSYM resource, listing offsets, symbol names, object/binary addresses, and sizes for `_display`, `_bar`, `_baz`, `_foo`, and `_altfoo`. This is binary-tooling data for proxy relinking; the sharp edges are address consistency and zero-sized/externally shifted symbol cases like `_baz`.

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/reflection_metadata.yaml`
Large reduced `obj2yaml` dump of a Mach-O object containing Swift reflection sections such as `__swift5_typeref`, `__swift5_fieldmd`, `__swift5_assocty`, and a dense string table of Swift metadata symbols. It is a dsymutil fixture for preserving reflection metadata and relocations; study section names, relocation forms, and linker-option load commands rather than the raw hex payload.

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/remarks/fat.macho.remarks.x86.c`
Tiny source plus regeneration recipe for dual-arch remark binaries; `main` just returns `0`. Its main value is documenting the exact `clang`/`lipo` pipeline that produced the fat Mach-O remark fixtures, so command-line flags are the key configuration surface.

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/scattered-reloc/1.s`
Hand-edited ARMv7 assembly fixture whose DWARF `DW_AT_location` for `_bar` was changed to `_bar + 16` to force a scattered relocation in debug info. It exists because LLVM would not naturally emit this case; the main risk is that any assembler or DWARF format drift can invalidate the crafted relocation.

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/swift-interface.s`
Reduced x86_64 Mach-O assembly for an empty Swift program with imported modules `Foo`, `Swift`, `Foundation`, and `_Concurrency`, encoded in DWARF as `DW_TAG_module`/`DW_TAG_imported_module`. It tests dsymutil handling of parseable Swift interface import paths; fragile points are the exact debug-string offsets and nonstandard LLVM DWARF attributes.

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/test.yaml`
Smaller Swift Mach-O YAML object than `reflection_metadata.yaml`, still carrying key `__swift5_*` sections, linker options, and Swift symbol strings. It is a compact dsymutil fixture for Swift metadata/debug-link behavior; the important study items are the minimal section set and symbol-table shape.

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/DWARFLinkerParallel/dead-stripped.cpp`
Parallel-linker test source for dead-stripped debug entities: namespace `N` contains dead globals/functions, while top-level `foo()` keeps the CU alive. FileCheck expectations focus on pruning `low_pc`, `high_pc`, and locations for dead imported entities without deleting required namespace/import structure.

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/DWARFLinkerParallel/empty_range.s`
Handwritten x86_64 DWARF with a subprogram whose `DW_AT_ranges` points at an empty `.debug_ranges` entry. It verifies parallel dsymutil does not crash and drops the CU entirely; the critical configuration is the intentionally malformed range list.

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/DWARFLinkerParallel/inlined-static-variable.cpp`
Parallel-linker test for function-local statics in dead but inlined functions: `removed()` and `not_removed()` each own a static used through `foo()`. Expected output keeps variables `a` and `b` alive with `DW_OP_addr` locations even when their defining functions lack code ranges.

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/DWARFLinkerParallel/odr-anon-namespace.cpp`
Two-object ODR test where anonymous-namespace type `C` should not be over-uniqued across compile units; `#line 42` deliberately perturbs FILE1. The integration point is parallel DWARF type uniquing, with the known compatibility risk called out in comments.

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/DWARFLinkerParallel/odr-member-functions.cpp`
Three-variant parallel ODR test around `struct S`, overloaded inline `foo`, non-inline `bar`, and template `baz`. It checks that an artificial type unit owns canonical member declarations and that later CUs reference the right specifications and inlined abstract origins.

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/DWARFLinkerParallel/odr-uniquing.cpp`
Broad parallel ODR test covering nested types, namespaces, typedefs, unions, and anonymous namespaces, with both `--verify` and structural `dwarfdump` checks. It documents what should be uniqued across duplicated objects versus what intentionally remains per-CU, especially anonymous-namespace classes.

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/Inputs/call-site-entry.c`
Minimal C source for generating Mach-O binaries that contain DWARF call-site entries; `f()` is `optnone` and `main()` calls it once. The regeneration comments are the real payload, especially `-Xclang -disable-llvm-passes` to keep call-site info stable.

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/Inputs/dwarflinker-template-parameter-pack.map`
Tiny debug map for `pack.o` with a single symbol `__Z3foov` mapped from object to binary address. It is plumbing for a dsymutil template-parameter-pack test, so correctness depends entirely on symbol/address correspondence.

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/Inputs/tail-call.cpp`
Call-site-entry fixture targeting tail calls: `func1()` tail-calls `func2()`, while `main()` performs a regular call to `func1()`, and attributes suppress undesired optimizations elsewhere. The key study point is how `noinline` and `disable_tail_calls` isolate one tail-call site for debug info.

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/dead-stripped.cpp`
Classic-linker counterpart to the parallel dead-strip test: same namespace `N` pattern, but checks are phrased around keeping DIE shells while removing `DW_AT_location` and frame-base info from dead entities. It validates old-linker behavior rather than type-unit output.

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/dummy-debug-map.map`
Shared fake x86_64 debug map with entries for `1.o` through `4.o` and symbols including `__Z3foov`, template `baz<int>`, and function-local statics. It underpins many dsymutil tests; the important configuration is that missing files/symbols are tolerated, so tests can extend this map opportunistically.

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/empty_range.s`
Classic-linker version of the empty-range assembly test. Unlike the parallel variant, this one expects the CU and subprogram DIE to survive, so it is useful for contrasting linker-mode semantics around malformed range lists.

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/global_downgraded_to_static.c`
Two-compilation-unit Darwin test for a global that becomes effectively static after partial linking and symbol export filtering. The important symbol is `_global_to_become_static`; the test checks debug-map dumping, not runtime behavior.

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/inlined-static-variable.cpp`
Classic-linker test source matching the parallel one: dead inline functions contribute live statics through inlining into `foo()`. FileCheck here expects explicit subprogram/variable nesting rather than artificial type units, which is the main mode-specific distinction.

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/lit.local.cfg`
lit configuration gate for dsymutil X86 tests: disables the directory when `X86` is not in `config.root.targets`, adds LSAN suppressions when sanitizers are enabled, and recognizes `.test`, `.cpp`, `.m`, `.s`. This is test-harness glue; the risk is environment-dependent sanitizer noise.

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/modules-pruning.cpp`
Module-debug-info pruning test built with Clang modules and a synthetic `modules.modulemap`; the interesting symbol is `M::Template<T>::isRef`. It checks that dsymutil preserves the relevant nested module/class/member declaration path without emitting unrelated module clutter.

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/odr-anon-namespace.cpp`
Classic-linker analogue of the parallel anonymous-namespace ODR test. It checks that each CU’s variable `c` points at the correct per-file anonymous `C` rather than an over-uniqued shared type.

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/odr-fwd-declaration.cpp`
Three-file test for ODR evolution from forward declaration to complete definition of `struct S` through typedef chains `Sptr` and `Sptrptr`. It validates that later complete definitions replace earlier declarations in shared type references without breaking prior uses.

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/odr-fwd-declaration2.cpp`
Variant ODR test for nested forward declarations inside `struct A`, covering pointer, reference, and pointer-to-member references to `A::B`. The core risk surface is correct upgrade from declaration-only `B` to a complete nested definition while keeping surrounding type identities stable.

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/odr-member-functions.cpp`
Classic-linker ODR/member-function test for `struct S` with overloaded `foo` and templated `baz`. It ensures normal member declarations are reused from the first CU, while implicitly generated template instantiations can force a fresh structural type emission.

## `sources/llvm-project/llvm/test/tools/dsymutil/X86/odr-uniquing.cpp`
Classic/parallel `--no-odr` comparison test over duplicated objects containing `S`, `N::C`, `U`, `AliasForS`, and anonymous `AnonC`. It is the main behavioral spec for dsymutil’s type uniquing policy, including the explicitly non-uniqued union compatibility case.

## `sources/llvm-project/llvm/test/tools/dxil-dis/lit.local.cfg`
Simple lit gate: disables DXIL disassembler tests unless `config.dxil_tests` is enabled and only treats `.ll` files as tests. It is pure harness configuration.

## `sources/llvm-project/llvm/test/tools/gold/PowerPC/lit.local.cfg`
lit gate for PowerPC gold-plugin tests: requires both `ld_plugin` support and a `PowerPC` target. This prevents unsupported linker/plugin combinations from running.

## `sources/llvm-project/llvm/test/tools/gold/X86/Inputs/bcsection.s`
Minimal ELF assembly with a normal function and an embedded `.llvmbc` section populated by `.incbin "bcsection.bc"`. It is a gold-plugin input for tests involving embedded bitcode extraction; dependency is the external `bcsection.bc` file.

## `sources/llvm-project/llvm/test/tools/gold/X86/fatlto/fatlto.invalid.s`
Negative test input for gold LTO: it emits a `.llvm.lto` section with an invalid bitcode signature string. The purpose is strict error-path coverage, so the malformed magic is the key symbol/configuration.

## `sources/llvm-project/llvm/test/tools/gold/X86/lit.local.cfg`
X86-specific gold-plugin gate requiring `ld_plugin` and `X86` target availability. It only controls test selection.

## `sources/llvm-project/llvm/test/tools/gold/X86/multiple-data.s`
Assembly half of a section-ordering test: `_start` references `pat`, `dipsy`, and `tin`, while the RUN lines combine it with LTO bitcode and a section-ordering file. The important integration role is verifying that gold honors section ordering across native and LTO-produced data symbols.

## `sources/llvm-project/llvm/test/tools/gold/X86/v1.12/lit.local.cfg`
Version-sensitive lit gate that probes `gold -v`, parses `GNU gold` major/minor numbers, and requires at least 1.12. The risk is subprocess or output-format variance.

## `sources/llvm-project/llvm/test/tools/gold/X86/v1.16/lit.local.cfg`
Same pattern as the 1.12 gate but requiring gold 1.16+. It isolates tests that depend on newer linker behavior.

## `sources/llvm-project/llvm/test/tools/gold/lit.local.cfg`
Top-level gold test gate: requires `ld_plugin` and disables the suite under ASan/MSan/UBSan because gold cannot load instrumented plugins. This is defensive harness configuration.

## `sources/llvm-project/llvm/test/tools/llc/new-pm/lit.local.cfg`
Minimal llc new-pass-manager gate requiring X86 target support. No source logic beyond test enablement.

## `sources/llvm-project/llvm/test/tools/llvm-ar/Inputs/add-lib1.yaml`
Synthetic ELF relocatable with a single global absolute symbol `lib1` and minimal sections. It is an archive-member input used to test `llvm-ar` symbol-map updates across multiple libraries.

## `sources/llvm-project/llvm/test/tools/llvm-ar/Inputs/add-lib2.yaml`
Same structure as `add-lib1.yaml` but exporting `lib2`. The visible design intentionally isolates symbol-name differences for archive index tests.

## `sources/llvm-project/llvm/test/tools/llvm-ar/Inputs/add-lib3.yaml`
Third companion ELF fixture exporting `lib3`. Together the trio tests archive updates/order without extra binary complexity.

## `sources/llvm-project/llvm/test/tools/llvm-ar/Inputs/coff.yaml`
Minimal COFF object with `.text`, `.data`, `.bss`, and matching static section-definition symbols. It is a format fixture for archive tooling, useful for cross-format coverage against ELF/Mach-O/XCOFF inputs.

## `sources/llvm-project/llvm/test/tools/llvm-ar/Inputs/elf.yaml`
Minimal ELF relocatable fixture with only basic sections and a file symbol. It acts as a generic archive-member baseline for ELF format handling.

## `sources/llvm-project/llvm/test/tools/llvm-ar/Inputs/macho.yaml`
Minimal Mach-O object fixture with one `__text` section and an empty export trie. It is the Mach-O counterpart in archive-format tests, with low risk beyond field-layout exactness.

## `sources/llvm-project/llvm/test/tools/llvm-ar/Inputs/xcoff.yaml`
Tiny XCOFF fixture containing just a file header magic. It exists to ensure archive tooling can at least recognize the format.

## `sources/llvm-project/llvm/test/tools/llvm-ar/coff-weak.yaml`
COFF archive-index test containing undefined, weak-external-search-alias, weak-search-library, and weak-search-nolibrary symbols. The expected archive map includes only `WeakSearchAlias`, so the study point is how `llvm-ar`/`llvm-nm` choose searchable weak externals.

## `sources/llvm-project/llvm/test/tools/llvm-ar/ecsymbols.yaml`
ARM64EC archive-map test generator using a parameterized COFF `Machine` and three external symbols `a`, `b`, `c`. It verifies creation of both normal archive maps and `Archive EC map` sections depending on member architecture mix.

## `sources/llvm-project/llvm/test/tools/llvm-ar/no-symtab.yaml`
Format-agnostic archive test for `rcS` archives without symbol tables, built from a tiny ELF object with one global `symbol`. The expected behavior is simply that `llvm-nm --print-armap` prints no archive map.

## `sources/llvm-project/llvm/test/tools/llvm-as/lit.local.cfg`
lit gate for `llvm-as` tests requiring X86 target support. Pure test harness configuration.

## `sources/llvm-project/llvm/test/tools/llvm-cas/lit.local.cfg`
lit gate enabling on-disk CAS tests only when `config.have_ondisk_cas` is true. No source logic beyond feature detection.

## `sources/llvm-project/llvm/test/tools/llvm-cfi-verify/AArch64/function-only-check.s`
Harness-only test wrapper around a prebuilt object `%S/Inputs/function-only-check.o`, checking one `PROTECTED` indirect-control-flow instruction and summary counts. It validates the “function-only” mode rather than assembly semantics.

## `sources/llvm-project/llvm/test/tools/llvm-cfi-verify/AArch64/lit.local.cfg`
AArch64 gate for llvm-cfi-verify tests. It simply disables the directory when the target is absent.

## `sources/llvm-project/llvm/test/tools/llvm-cfi-verify/AArch64/protected-lineinfo.s`
Self-contained protected AArch64 CFI fixture: `main` validates an indirect call target against `.L.cfi.jumptable` before `blr x8`, and DWARF line info maps the protected call to `tiny.cc:9`. It tests both disassembly analysis and source-line reporting; the jump-table aliasing via `.set _Z1av/_Z1bv` is the key implementation trick.

## `sources/llvm-project/llvm/test/tools/llvm-cfi-verify/AArch64/unprotected-lineinfo.s`
Unprotected counterpart where `main` performs a raw `blr x8` after selecting `_Z1av` or `_Z1bv`, with only ordinary DWARF line info. It should be flagged as `FAIL_BAD_CONDITIONAL_BRANCH`, so the useful comparison is what logic is missing relative to the protected jump-table form.

## `sources/llvm-project/llvm/test/tools/llvm-cfi-verify/Unsupported/arm-protected-lineinfo.s`
ARMv7 version of the protected-jump-table pattern, but the test expects llvm-cfi-verify to reject the architecture as unsupported. The assembly still mirrors real ARM CFI idioms, so it doubles as a boundary-case fixture for disassembler initialization failure.

## `sources/llvm-project/llvm/test/tools/llvm-cfi-verify/Unsupported/lit.local.cfg`
ARM-target gate for unsupported-architecture tests. It ensures the negative ARM case only runs when ARM backends exist.

## `sources/llvm-project/llvm/test/tools/llvm-cfi-verify/X86/Inputs/protected-lineinfo.s`
Protected x86_64 CFI assembly with a validated indirect `callq *%rax` guarded by range checks against `.L.cfi.jumptable`; `_Z1av` and `_Z1bv` alias jump-table slots. It is the canonical protected input reused by several higher-level tests.

## `sources/llvm-project/llvm/test/tools/llvm-cfi-verify/X86/Inputs/unprotected-fullinfo.s`
Unprotected x86_64 indirect-call fixture with full DWARF subprogram/parameter/variable/type info, not just line tables. It supports ignorelist and function-name matching tests by exposing names like `main`, `argc`, `argv`, and `ptr` in DWARF.

## `sources/llvm-project/llvm/test/tools/llvm-cfi-verify/X86/Inputs/unprotected-lineinfo.s`
Unprotected x86_64 fixture with only line-table-level DWARF. It isolates source-line reporting for a bad indirect call without extra function/type metadata.

## `sources/llvm-project/llvm/test/tools/llvm-cfi-verify/X86/Inputs/unprotected-nolineinfo.s`
Same control-flow pattern as the unprotected case but with no DWARF line information at all. Its role is to force the “Did you compile with `-g`?” error path.

## `sources/llvm-project/llvm/test/tools/llvm-cfi-verify/X86/dot-printing.s`
Test wrapper around the protected x86 input that enables `-print-graphs` and checks DOT output for the control-flow predecessor edges into the protected indirect call. It verifies visualization, not protection logic itself.

## `sources/llvm-project/llvm/test/tools/llvm-cfi-verify/X86/function-only-check.s`
Harness-only X86 test using a prebuilt object and checking summary statistics for one protected instruction. It covers the reduced output mode where source-line detail is not the focus.

## `sources/llvm-project/llvm/test/tools/llvm-cfi-verify/X86/ignorelist-expected-unprotected.s`
Uses the unprotected lineinfo object plus an ignorelist entry `src:*tiny*` so the bad indirect call becomes “Expected Unprotected” instead of a failure. The integration point is ignorelist source-path matching.

## `sources/llvm-project/llvm/test/tools/llvm-cfi-verify/X86/ignorelist-match-fun.s`
Similar to the previous file, but ignorelisting uses `fun:*main*` and relies on the full-DWARF input to match the function name. It specifically tests function-based ignorelist resolution.

## `sources/llvm-project/llvm/test/tools/llvm-cfi-verify/X86/ignorelist-unexpected-protected.s`
Protected input plus a matching ignorelist entry should report “Unexpected Protected”. This exercises the classification accounting when policy expects an unprotected site but sees a protected one.

## `sources/llvm-project/llvm/test/tools/llvm-cfi-verify/X86/indirect-cf-elimination.s`
Protected-lineinfo derivative with an extra hand-written `fake_function` containing an indirect `callq *%rax` but no line-table info. The test ensures llvm-cfi-verify excludes unattributed indirect CF instructions from summary statistics.

## `sources/llvm-project/llvm/test/tools/llvm-cfi-verify/X86/lit.local.cfg`
X86 gate for llvm-cfi-verify tests. No additional logic.

## `sources/llvm-project/llvm/test/tools/llvm-cfi-verify/X86/protected-lineinfo.s`
High-level test wrapper around the protected x86 input, checking one `PROTECTED` report at `tiny.cc:11`. It is the concise behavioral assertion for the reusable fixture.

## `sources/llvm-project/llvm/test/tools/llvm-cfi-verify/X86/unprotected-lineinfo.s`
High-level wrapper around the unprotected x86 lineinfo input, expecting one `FAIL_BAD_CONDITIONAL_BRANCH` at `tiny.cc:11`. It complements the protected wrapper.

## `sources/llvm-project/llvm/test/tools/llvm-cfi-verify/X86/unprotected-nolineinfo.s`
High-level wrapper around the no-lineinfo input, checking the missing-DWARF diagnostic. It validates front-end error messaging rather than CFG analysis.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/binary-formats.canonical.json`
Canonicalized `llvm-cov export` JSON expectation for a one-line `main`, with exact `files`, `functions`, `totals`, and version `3.1.0`. It serves as a stable schema/output contract; brittleness comes from versioned JSON shape.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/branch-c-general-single.yaml`
Synthetic ELF coverage-mapping object containing many `__llvm_covfun` records, one `__llvm_covmap`, and profile-name data for `branch-c-general.c`. It is a binary fixture for branch-coverage rendering tests; the key study point is section/symbol layout, not the opaque record bytes.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/branch-c-general.c`
Source exercising a broad catalog of branch constructs: loops, conditionals, early exits, gotos, switches, large case ranges, boolean operators, ternaries, and do-while fallthrough. It is the semantic reference for branch-coverage expectations, so the inline `CHECK` annotations are the primary “spec.”

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/branch-logical-mixed-single.yaml`
Compact ELF coverage fixture for `branch-logical-mixed.cpp`, with one large `func` coverage record and one for `main`. It exists to decouple logical-operator branch rendering tests from recompilation.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/branch-logical-mixed.cpp`
C++ source that combines relational comparisons into layered `&&`/`||` expressions and then branches on the resulting booleans. It targets branch accounting in mixed logical expressions; the main study value is how short-circuit counts propagate through nested conditions.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/branch-macros-single.yaml`
ELF coverage fixture for `branch-macros.cpp`, holding separate coverage records for `func`, `func2`, and `main`. It supports macro-expansion branch tests where source locations come from chained macro definitions.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/branch-macros.cpp`
Macro-heavy branch test: `COND1`..`COND4` and `MACRO1`..`MACRO3` expand into layered boolean logic used in `func` and `func2`. It studies whether llvm-cov reports branch counts at macro-definition locations as well as use sites.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/branch-showBranchPercentage.c`
Branch-coverage source designed for percentage output rather than raw counts, with compound boolean expressions, ternaries, loops, and switches. The important integration note is the external `__llvm_profile_write_file` declaration and the percentage-oriented `CHECK` comments.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/branch-templates-single.yaml`
ELF coverage fixture for templated branch tests, containing separate coverage records for `func<int>`, `func<bool>`, `func<float>`, and `main`. It verifies per-instantiation coverage separation at the binary format level.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/branch-templates.cpp`
Template source where `func<T>` branches on `x`, and `main` calls three instantiations with different truthiness. It demonstrates that llvm-cov should attribute branch counts per template instantiation, not only to the template definition.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/coverage_prefix_map/bar.h`
Inline header function `bar()` returning `0`. It is a trivial dependency for prefix-map/path-remapping tests, where file naming matters more than logic.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/coverage_prefix_map/main.cc`
Includes `bar.h`, defines `foo()`, and calls `bar()` from `main()`. The source exists mainly to create coverage data spanning a main file and a header under path-prefix remapping.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/dir-with-filtering1.cpp`
Tiny file with `f1()` and `main()`. It is a directory-filtering input where the file’s presence and path are more important than behavior.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/dir-with-filtering2.cpp`
Second directory-filtering input, defining `f2()` and `f3()` with no `main()`. It complements `dir-with-filtering1.cpp` to test per-file selection in reports.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/directory_coverage/a0/a1/a2.cc`
Specialization `equal<int>` implementation inside a nested directory tree. It is part of a multi-directory coverage aggregation test, so relative path structure is the key integration detail.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/directory_coverage/b0/b1.h`
Header declaring `add` and `sub`. It is a shared dependency for directory-coverage tests and helps create cross-file report grouping.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/directory_coverage/b0/b1_1.cc`
Implements `add`. Its value is mostly as one leaf in directory-based coverage rollups.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/directory_coverage/b0/b1_2.cc`
Implements `sub`. It pairs with `b1_1.cc` to ensure sibling-source aggregation works.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/directory_coverage/c0/c1/c2.h`
Header declaring `mul`/`div` and optionally defining `div` when `DEF` is set. It intentionally mixes declaration-only and header-defined code to exercise coverage treatment of included definitions.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/directory_coverage/c0/c1/c2_1.cc`
Implements `mul`. It is a normal source sibling to the header-defined `div` case.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/directory_coverage/c0/c1/c2_2.cc`
Defines `DEF` and includes `c2.h`, causing `div` to be instantiated from the header. It is a compact way to generate covered code whose source is a header file.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/directory_coverage/header.h`
Umbrella header including `b1.h` and `c2.h` and declaring template `equal<T>`. It ties the directory-coverage subtree together for `main.cc`.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/directory_coverage/main.cc`
Main driver using `add`, `sub`, `mul`, `div`, and `equal` from several nested directories. It is the top-level executable source for directory coverage aggregation across headers and sources.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/instrprof-comdat.h`
Template class `FOO<T>` with an instrumented loop-heavy member `DoIt`; the comments note checked-in coverage mappings and a known historic line-count bug. It is a COMDAT/header-instantiation coverage fixture, so reuse across translation units is the main study area.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/mcdc-const-folding.cpp`
Large set of boolean-return helpers `case0` through `casen` covering constant-folded `&&`/`||` combinations with one or two variables. It is an MC/DC-oriented source probing how constant operands reduce decision complexity and condition independence.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/mcdc-const.cpp`
Small MC/DC decision source where the condition `(a && 1) || (0 && d) || 0` contains folded constants but still produces observable decision behavior over several test calls. It is useful for verifying that irrelevant constant conditions do not inflate MC/DC requirements.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/mcdc-general.cpp`
General MC/DC source with three distinct compound decisions: disjunctive pairs, nested `if`s, and multiline conjunctions. The test calls cover different truth assignments to probe condition independence across several structural forms.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/mcdc-macro.c`
MC/DC macro test where `C`, `D`, `E`, and `F` expand into constant and relational conditions inside three `if` statements. It checks whether macro-expanded decisions preserve meaningful condition accounting and source mapping.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/mcdc-maxbs.c`
Small C source with `RANGE` macro and alphabetic checks, plus a ternary in `main()`. It is designed to stress MC/DC bitset sizing/branch-space limits with compact but compound boolean expressions.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/multiple_objects/header.h`
Header with inline `f1`, template `f2`, and inline `f3`, where `DEF` controls whether boolean branches are present. It is shared by multiple TUs to test coverage merging across differently instantiated or differently preprocessed objects.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/multiple_objects/use_1.cc`
Defines `DEF`, includes `header.h`, and calls `f1` plus `f2` with `int*` and `float*`. It generates one side of the multi-object coverage merge where branchy inline/template bodies are present.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/multiple_objects/use_2.cc`
Undefines `DEF`, includes `header.h`, uses `f1`, `f2` on different pointer types, `f3`, and a local `foo()`. It is the contrasting object where many shared inline/template bodies are compiled without the branchy paths.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/multiple_objects_not_all_instrumented/instrumented.cc`
Instrumented file with `f1()` and `main()` calling it. It partners with an uninstrumented object to ensure llvm-cov tolerates mixed binaries.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/multiple_objects_not_all_instrumented/not_instrumented.cc`
Uninstrumented source with an empty `main()`. It exists only as the negative/control half of the mixed-instrumentation scenario.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/multithreaded_report/abs.h`
Template absolute-value helper with one branch. It is header-only logic reused by both `bytes.cc` and `words.cc` in multithreaded-report tests.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/multithreaded_report/bytes.cc`
`loopBytes()` iterates over all `uint8_t` values, combining `logarithm`, `abs`, and `pow` on integer and floating totals. It is one workload shard for multithreaded report generation, with the main risk being heavy iteration counts rather than logic complexity.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/multithreaded_report/bytes.h`
Declares `loopBytes()` and defines `logarithm(uint8_t)` via `log`. It provides the byte-sized API surface for the multithreaded report test.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/multithreaded_report/main.cc`
Main driver calling `loopBytes()` and `loopWords()` and folding results into a boolean return status. It forces report generation over multiple TUs with shared headers.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/multithreaded_report/pow.h`
Simple templated power helper using repeated squaring-by-mutation in a `while (--p)` loop. It is shared compute logic used to create nontrivial coverage in both byte and word workloads.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/multithreaded_report/words.cc`
`loopWords()` mirrors `loopBytes()` but iterates over all `uint16_t` values, making it the heavier companion workload. It helps stress multithreaded report aggregation over larger execution counts.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/multithreaded_report/words.h`
Declares `loopWords()` and defines `logarithm(uint16_t)`. Like `bytes.h`, its main role is to separate coverage by source file and type width.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/name_allowlist.cpp`
Six trivial functions `func1`..`func6`, all returning `1`. It is a name-filtering fixture where symbol names, not behavior, drive the test.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/name_whitelist.cpp`
Same shape as `name_allowlist.cpp`, likely retained for compatibility with older “whitelist” terminology. It supports tests around function-name based selection.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/prefer_used_to_unused.cpp`
Main program that calls `sampleFunc(5)` and `simpleFunc(5)` from a header not shown here. The visible file’s role is to create coverage conditions where “used” definitions should win over unused alternatives.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/prevent_false_instantiations.cpp`
Calls macro `DO_SOMETHING()` from two functions before executing both in `main()`. It is a fixture for avoiding spurious template or macro-instantiation coverage duplication.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/relative_dir/header.h`
Inline `f()` returning `0`. This header exists primarily to test relative-directory path handling in coverage reports.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/relative_dir/main.c`
Includes `header.h` and returns `f()` from `main()`. Its logic is trivial; file path relationships are the real test surface.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/showExpansions.json`
Snippet of expected JSON export proving that macro expansions are emitted with source filenames and a region like `[24,5,24,17,100,0,1,1]`. It is a narrow schema assertion for expansion reporting.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/showLineExecutionCounts-single.yaml`
Single-function ELF coverage fixture for `showLineExecutionCounts.cpp`, with one `__llvm_covfun` record and standard covmap/name sections. It decouples display-format tests from recompilation.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/showLineExecutionCounts.cpp`
Display-format test source mixing uncovered comment lines, covered branches, loops, and ternaries, with checks for text, HTML, binary, and filtered output. The code is secondary to the annotated presentation contract.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/sources_specified/abs.h`
Header function `abs(int)` with a simple branch. It is one of several sources used to test source-file inclusion/exclusion in reports.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/sources_specified/extra/dec.h`
Header function `dec(int)` that actually returns `x + 1`, despite its name. That mismatch is visible and worth noting when reading coverage expectations.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/sources_specified/extra/inc.h`
Header function `inc(int)` returning `x + 1`. It pairs with `dec.h` in source-selection tests.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/sources_specified/main.cc`
Includes `abs.h`, `dec.h`, and `inc.h`, but only calls `inc` and `abs`. It is meant to prove that report filtering/source specification can distinguish included-but-unused headers.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/universal_bin_wrapping_archives/obj1.c`
Defines `f1()`. It is one archive-wrapped-universal-binary member source where symbol presence matters more than behavior.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/universal_bin_wrapping_archives/obj2.c`
Defines `f2()`. It complements `obj1.c` in archive/universal-binary coverage plumbing.

## `sources/llvm-project/llvm/test/tools/llvm-cov/Inputs/zeroFunctionFile.h`
Header intentionally containing no functions, only macro `NOFUNCTIONS(x)`. It is a corner-case coverage input for files that should appear with zero functions.

## `sources/llvm-project/llvm/test/tools/llvm-cov/binary-formats.c`
Top-level test source plus RUN lines for reading coverage from Mach-O, Linux ELF, and Wasm binaries and exporting canonical JSON. The visible code is just `main`; the substantive content is the multi-format coverage-compatibility matrix in the commands.

## `sources/llvm-project/llvm/test/tools/llvm-cov/combine_expansions.cpp`
Macro-expansion coverage test where `DO_SOMETHING` nests `SIMPLE_OP`, and `main` invokes it twice. It checks that repeated expansions are combined cleanly in `llvm-cov show`.

## `sources/llvm-project/llvm/test/tools/llvm-cov/compilation_dir.c`
Single-line `main()` used to test `-compilation-dir` remapping during `llvm-cov show`. The source is intentionally minimal because path handling is the only concern.

## `sources/llvm-project/llvm/test/tools/llvm-cov/deferred-region.cpp`
Control-flow-heavy coverage test for deferred region markers: early returns, `for`/`while` loops, breaks, continues, throws, gotos, and `if/else`. The paired `MARKER` expectations make this effectively a spec for how llvm-cov dumps region highlights.

## `sources/llvm-project/llvm/test/tools/llvm-cov/double_dots.c`
Tiny `main()` repurposed to test path normalization when source paths contain `..`, relative index output, and index-file creation failures. The logic is irrelevant; report path handling is everything.

## `sources/llvm-project/llvm/test/tools/llvm-cov/gcov/Inputs/test.cpp`
Moderately complex C++ gcov fixture with globals, a virtual method `A::B`, several helper functions, nested loops, a switch, and an enormous `uint64_t` loop. It generates rich gcov data across branches, calls, and dead code like the unreachable `return more_useless()`.

## `sources/llvm-project/llvm/test/tools/llvm-cov/gcov/Inputs/test.h`
Header defining polymorphic `struct A` with virtual `B()`. It supports the gcov fixture’s class method coverage.

## `sources/llvm-project/llvm/test/tools/llvm-cov/gcov/Inputs/tmpl.cpp`
Tiny template gcov input where `main()` calls `test<1>()` and `test<2>()`. It is useful for template instantiation handling in gcov output.

## `sources/llvm-project/llvm/test/tools/llvm-cov/gcov/gcov-12.c`
gcov-format compatibility test for version 12, using loops, math calls, and an `if/else` inside a reverse loop. The source drives expected `.gcov` line counts, while the RUN lines validate header fields and output generation.

## `sources/llvm-project/llvm/test/tools/llvm-cov/gcov/gcov-4.7.c`
Same coverage shape as the v12 test but targeting gcov formats in the 4.7–7 range. It mainly differs in expected header metadata such as `Programs:1`.

## `sources/llvm-project/llvm/test/tools/llvm-cov/gcov/gcov-8.c`
gcov 8 compatibility test with extra checks for branch summaries and intermediate format (`-i`). It is the most format-rich gcov case here, asserting both human-readable and machine-readable output.

## `sources/llvm-project/llvm/test/tools/llvm-cov/gcov/gcov-9.c`
gcov 9 compatibility test, structurally similar to the other versioned cases. Its role is to pin support for another on-disk gcov format revision.

## `sources/llvm-project/llvm/test/tools/llvm-cov/ifdef.c`
Coverage dump/highlight test for an `if (0)` containing preprocessor-disabled lines. It checks that line highlighting handles `#if 0` regions sensibly without fabricated execution counts.

## `sources/llvm-project/llvm/test/tools/llvm-cov/lit.local.cfg`
Top-level llvm-cov lit config enabling `.test`, `.m`, `.cpp`, `.c`, and `.h` files. It is simple harness metadata for test discovery.
