## `sources/llvm-project/clang/test/DebugInfo/Generic/bitfield-0-struct.c`
Purpose: regression test for DWARF bitfield member emission around zero-width bitfields on `x86_64` vs `amdgcn`. Important symbols are the struct variants (`First`, `Second`, `Several`, `None_*`) and `FileCheck` prefixes `SEPARATOR/NOSEPARATOR/BOTH`, which encode whether zero-width separators become explicit `DIDerivedType` members. Dependencies/integration: target layout rules, `DIFlagBitField`, offsets, `extraData`, and `aligned(4)` on `None_C`; risk is high brittleness to ABI/layout or frontend debug-info policy changes.

## `sources/llvm-project/clang/test/DebugInfo/Generic/block-decl.c`
Purpose: verifies a block variable assignment and the generated block invoke entry share the same source line in debug locations. Key symbols are `main`, `blockptr`, and the checked `!DILocation` pair `ASSIGNMENT/BLOCK_ENTRY`. Integration point is Clang block lowering with `-fblocks`; risk is line-number drift from source edits or changed block prologue placement.

## `sources/llvm-project/clang/test/DebugInfo/Generic/block-expr.c`
Purpose: checks `__block` variable debug expressions for escaping, `noescape`, local, dead-code-captured, and unused block captures. Important symbols are `test_escape_func`, `test_noescape_func`, `test_local_block`, `test_unused`, plus `DW_OP_plus_uconst` / `DW_OP_deref` shapes in `DIExpression`. Integration role is block capture lowering and debug variable location modeling; risk is optimizer or capture-layout changes invalidating exact expression stacks.

## `sources/llvm-project/clang/test/DebugInfo/Generic/block-out-return.c`
Purpose: validates block parameter numbering when the ABI inserts an out-parameter for struct return. Important symbols are `BigStruct_t`, block `a`, and the checked argument numbers for `.block_descriptor` and `param`. This sits at the intersection of block ABI lowering and `DILocalVariable(arg:)`; risk is target ABI or numbering logic regressions.

## `sources/llvm-project/clang/test/DebugInfo/Generic/block-vars.c`
Purpose: ensures block invoke functions keep debug info for the synthetic block descriptor parameter, and shows optimized builds may replace metadata-only uses with `poison`. Key items are `__f_block_invoke`, `.block_descriptor`, and `CHECK` vs `CHECK-OPT`. Integration is between block codegen, `dbg_declare/dbg_value`, and LLVM optimization passes such as dead-arg elimination; risk is sensitivity to IR canonicalization.

## `sources/llvm-project/clang/test/DebugInfo/Generic/block.c`
Purpose: verifies debug type emission for struct members that are pointers to blocks. Important symbols are `inStruct`, `voidBlockPtr`, `intBlockPtr`, synthetic `__FuncPtr`, `__block_descriptor`, and the expected `DISubroutineType` signatures. Integration role is block pointer type lowering into debug metadata; risk is target-independent but sensitive to block runtime type naming.

## `sources/llvm-project/clang/test/DebugInfo/Generic/bounds-checking-debuginfo.c`
Purpose: large end-to-end check for array-bounds sanitizer instrumentation annotated with debug info in both trap and handler modes. Important configuration is `-fsanitize=array-bounds`, `-fsanitize-trap`, `-fsanitize-annotate-debug-info`, and the artificial inline frames `__ubsan_check_array_bounds` / trap message subprograms. Integration covers frontend sanitizer insertion, `!nosanitize`, branch weights, and inlined-at debug locations; risk is high because exact IR, metadata numbering patterns, and artificial frame naming are tightly asserted.

## `sources/llvm-project/clang/test/DebugInfo/Generic/bpf-debug-info-unref.c`
Purpose: ensures unreferenced BPF declarations do not produce debug entries. Key symbols are `unref`, `unref2`, `unused`, and `unused2`, with negative checks for `!DISubprogram` and `!DIGlobalVariable`. Integration is debug-info emission pruning for the BPF target; risk is mainly policy changes around declaration retention.

## `sources/llvm-project/clang/test/DebugInfo/Generic/builtin-preserve-access-index-array.c`
Purpose: verifies `__builtin_preserve_access_index` on a struct-array access emits both preserve-access intrinsics and matching debug metadata nodes. Important symbols are `struct s1`, `unit1`, `llvm.preserve.struct.access.index`, and `llvm.preserve.array.access.index`. Integration role is BPF-style typed access preservation tied back to `DICompositeType`; risk is sensitivity to intrinsic signatures and metadata attachment rules.

## `sources/llvm-project/clang/test/DebugInfo/Generic/cc.c`
Purpose: checks calling-convention attributes map to the expected DWARF calling-convention codes across Linux, Windows, i386, x86_64, and ARM. Important symbols are the various `add_*` functions and attributes such as `ms_abi`, `regcall`, `stdcall`, `pcs("aapcs")`, `swiftcall`, etc. Integration is frontend attribute parsing to `DISubroutineType(cc:)`; risk is platform-conditional coverage and target-specific enum mapping changes.

## `sources/llvm-project/clang/test/DebugInfo/Generic/cfi-check-fail-debuginfo.c`
Purpose: validates CFI icall instrumentation with debug-info annotation, especially the artificial inlined frame for `__ubsan_check_cfi_icall`. Key symbols are `caller`, `llvm.type.test`, `__cfi_slowpath`, `!type` metadata, and the trap/debug locations. Integration spans CFI lowering, type metadata, and debug inline-at chains; risk is exact hash/type strings and optimizer-shaped IR.

## `sources/llvm-project/clang/test/DebugInfo/Generic/cfi-icall-generalize-debuginfo.c`
Purpose: tests that CFI icall pointer-generalization changes the type-test metadata string while leaving ordinary debug types intact. Important symbols are `f`, `g`, the generalized metadata strings like `"_ZTSFPvPKvS_E.generalized"`, and retained `DILocalVariable` types for `const char*` / `const char**`. Integration is CFI signature mangling plus debug annotation; risk is string-format brittleness and dependence on generalization policy.

## `sources/llvm-project/clang/test/DebugInfo/Generic/cfi-icall-normalize2-debuginfo.c`
Purpose: checks experimental integer normalization for CFI icalls and the corresponding normalized type metadata strings. Important symbols are `foo`, `bar`, `baz`, normalized manglings like `u3i32`, and artificial `__ubsan_check_cfi_icall` frames. Integration role is cross-language CFI signature normalization combined with debug metadata; risk is encoded-name churn and optimizer-dependent control-flow shape.

## `sources/llvm-project/clang/test/DebugInfo/Generic/codeview-buildinfo.c`
Purpose: verifies CodeView `LF_BUILDINFO` contents, command-line embedding policy, reproducibility filtering, and source-path stripping. Important config is `clang_cl`, `/Z7`, `-gcodeview-command-line`, `-gno-codeview-command-line`, `-fdebug-compilation-dir`, and the negative checks that source filenames and `-fmessage-length` stay out of the embedded cc1 line. Integration touches driver-to-CodeView plumbing and object/PDB type records; risk is strong dependence on driver spelling and path normalization.

## `sources/llvm-project/clang/test/DebugInfo/Generic/codeview-heapallocsite.c`
Purpose: checks `!heapallocsite` metadata on allocator calls in CodeView mode, including cast-sensitive type selection. Important symbols are `alloc_void`, `alloc_foo`, locals `p/w/q/r`, and the `Foo` vs `Bar` `DICompositeType` attachments. Integration role is `__declspec(allocator)` lowering with heap-allocation-site typing; risk is cast-walk policy changes.

## `sources/llvm-project/clang/test/DebugInfo/Generic/codeview-unnamed.c`
Purpose: ensures unnamed local C structs remain unnamed in both DWARF and CodeView debug metadata. Key symbol is local variable `one` with an anonymous `struct { int bar; }`. Integration is anonymous type emission; risk is minimal but sensitive to accidental name/identifier synthesis.

## `sources/llvm-project/clang/test/DebugInfo/Generic/compilation-dir.c`
Purpose: validates `-fdebug-compilation-dir` handling, default directory capture, and path remapping in `DIFile`. Important config is the two spellings of `-fdebug-compilation-dir`, plus `-main-file-name` cases that distinguish remapped filename vs empty directory. Integration is source-path canonicalization into debug metadata; risk is path policy churn.

## `sources/llvm-project/clang/test/DebugInfo/Generic/crash.c`
Purpose: pure crash-regression test for complex block/nested-call parsing plus a later empty-line-marker section. Important symbols are `LEGACY_dispatch_call`, nested blocks around `dispatch_async`, and the trailing `# 1 ""` / `PS p2` fragment. Integration role is frontend robustness rather than semantic checking; risk is mostly parser/codegen crash recurrence.

## `sources/llvm-project/clang/test/DebugInfo/Generic/dbg-const-int128.c`
Purpose: ensures a referenced static `__uint128_t` constant global is emitted without an `expr:` constant-value encoding in debug info. Important symbols are `ro`, `foo`, `bar`, and the negative `CHECK-NOT: expr:`. Integration is global constant debug-value emission for wide integers across ELF and XCOFF; risk is policy changes for constant folding into `DIGlobalVariableExpression`.

## `sources/llvm-project/clang/test/DebugInfo/Generic/dbg-info-all-calls-described.c`
Purpose: matrix test for when `DIFlagAllCallsDescribed` should appear based on DWARF version, tuning, optimization, and `-gno-call-site-info`. Important symbols are declarations/definitions `declaration1..4` and `force_irgen`, plus the `HAS-ATTR/NO-ATTR/LINE-TABLES-ONLY` modes. Integration role is call-site info feature gating in `DISubprogram`; risk is feature-policy changes across debugger tunings.

## `sources/llvm-project/clang/test/DebugInfo/Generic/debug-info.c`
Purpose: miscellaneous regression bucket for historic debug-info bugs: anonymous `typeof` structs, opaque pointers, recursive structs, flexible arrays, typedefs, `__uint128_t`, vector types, and integral basic types. Important symbols include `OPAQUE/PTR`, `struct s0`, `struct foo`, `barfoo`, `foo128`, and `uint64x2_t`. Integration is broad frontend debug-type emission; risk is low individually but coverage is intentionally heterogeneous.

## `sources/llvm-project/clang/test/DebugInfo/Generic/debug-label-inline.c`
Purpose: verifies `DILabel` and `dbg.label` survive inlining with correct `inlinedAt` location. Important symbols are inline `f1`, label `top`, caller `f2`, and retainedNodes containing the label metadata. Integration is label debug-info emission plus inline location rewriting; risk is inliner/location handling regressions.

## `sources/llvm-project/clang/test/DebugInfo/Generic/debug-line-1.c`
Purpose: checks that a `break` in a `switch` still materializes a basic block carrying line info so stepping/counting works. Key symbol is `f` with `switch(x)` and the checked `sw.bb`/`sw.epilog` branch. Integration is CFG formation with debug locations under asserts; risk is optimizer or CFG simplification altering block structure.

## `sources/llvm-project/clang/test/DebugInfo/Generic/debug-prefix-map.c`
Purpose: extensive path-rewrite test for `-fdebug-prefix-map` / `-ffile-prefix-map`, including headers, compilation dir, sysroot, relative replacements, and overlapping map precedence. Important config is the multiple run lines and checks `CHECK-X/CHECK-Y/CHECK-REMAP-Y`. Integration is debug path canonicalization across `DIFile`, `DICompileUnit(sysroot:)`, and included headers; risk is high because of path separator/platform normalization subtleties.

## `sources/llvm-project/clang/test/DebugInfo/Generic/debug-prefix-map.cpp`
Purpose: C++ companion to prefix-map tests, specifically ensuring preferred rewritten paths appear in synthesized unnamed-struct function names. Key symbol is global `new an` and the checked `DISubprogram(name: "(unnamed struct at ./UNLIKELY_PATH/empty...")`. Integration is source-location text generation for unnamed entities; risk is formatting drift.

## `sources/llvm-project/clang/test/DebugInfo/Generic/embed-source.c`
Purpose: checks `-gembed-source` adds source text into `DIFile(source:)` while default mode omits it. Important config is `NOEMBED` vs `EMBED` using an external input file. Integration is compile-unit file metadata enrichment; risk is straightforward but sensitive to exact escaping/newline encoding.

## `sources/llvm-project/clang/test/DebugInfo/Generic/enum-case-val.c`
Purpose: ensures enum constants referenced only in `switch case` labels still produce proper `DIEnumerator` metadata, including through implicit casts. Important symbols are anonymous enums `{A=1}` and `{B=2}`, plus `func1/func2`. Integration is debug-type retention for case-label constants; risk is enum-type pruning regressions.

## `sources/llvm-project/clang/test/DebugInfo/Generic/enum-extensibility.c`
Purpose: verifies Apple enum extensibility annotations map to `enumKind` in `DICompositeType`. Important symbols are `ClosedEnum`, `OpenEnum`, flag-enum variants, and `MixedEnum` with conflicting attributes. Integration role is attribute lowering into debug metadata; risk is attribute precedence changes, especially the mixed case resolving to `Open`.

## `sources/llvm-project/clang/test/DebugInfo/Generic/enum.c`
Purpose: checks forward-declared enums and later definitions unify correctly in debug info, preserving enumerator value `-1`. Important symbols are `enum e`, `func`, and `E = -1`. Integration is deferred enum completion in debug types; risk is uniquing/fwd-decl completion bugs.

## `sources/llvm-project/clang/test/DebugInfo/Generic/enum.cpp`
Purpose: comprehensive C++ enum-class test for all underlying integer kinds, signedness, values, and presence/absence of `DIFlagEnumClass`. Important symbols are `E0` through `E8`. Integration spans enum base-type selection and `DIEnumerator(isUnsigned:)`; risk is target type-size assumptions and wide-value formatting.

## `sources/llvm-project/clang/test/DebugInfo/Generic/enum2.c`
Purpose: ensures an unscoped enum on i386 uses the expected underlying `unsigned int` debug base type and emits `MAX = 0`. Key symbols are `enum e { MAX }` and assignment `v = MAX`. Integration is ABI-based enum base-type choice; risk is target-specific underlying-type rules.

## `sources/llvm-project/clang/test/DebugInfo/Generic/extern-basic.c`
Purpose: checks referenced external globals and function pointers on BPF get declaration-only `DIGlobalVariable` entries with correct types. Important symbols are `ch`, `ch2`, `foo`, and tests `test/test2/test3`. Integration is emission of extern declarations only when used; risk is declaration dedup/type-shape regressions.

## `sources/llvm-project/clang/test/DebugInfo/Generic/extern-basic.cpp`
Purpose: C++ variant validating extern templated global emission in namespace scope. Important symbols are `foo::S<char>`, extern `s`, namespace metadata, member `x`, and template parameter metadata. Integration covers instantiated template types plus extern global declarations; risk is template debug naming/identifier drift.

## `sources/llvm-project/clang/test/DebugInfo/Generic/extern-call.c`
Purpose: tests when extern function declarations need `DISubprogram` entries to support entry values or GDB tail-call reconstruction, and ensures they are not incorrectly stored in `retainedTypes`. Important symbols are externs `fn1`, `memcmp`, `__some_reserved_name`, and local caller `fn2`. Integration is declaration debug emission policy driven by optimization/tuning; risk is subtle consumer-policy changes.

## `sources/llvm-project/clang/test/DebugInfo/Generic/extern-callback.c`
Purpose: distinguishes declared-vs-defined callback functions when their addresses are used, on BPF. Important symbols are `do_work1` (declare only), `do_work2` (later defined), `bpf_helper1`, and `prog*` functions. Integration is attaching `!dbg` to declarations used as function pointers; risk is declaration/definition coalescing regressions.

## `sources/llvm-project/clang/test/DebugInfo/Generic/extern-duplicate.c`
Purpose: ensures duplicate identical extern declarations do not create duplicate `DIGlobalVariable` nodes. Key symbol is `extern char ch;` repeated twice. Integration is declaration deduplication; risk is metadata uniquing regressions.

## `sources/llvm-project/clang/test/DebugInfo/Generic/extern-multi.c`
Purpose: checks multiple referenced extern declarations of different kinds in one TU all get emitted once with correct types. Important symbols are `ch`, local extern `sh`, function pointer `foo`, and tests `test/test2`. Integration is mixed declaration tracking; risk is partial pruning or malformed function-pointer type metadata.

## `sources/llvm-project/clang/test/DebugInfo/Generic/extern-unused.c`
Purpose: negative test that unused extern globals and function pointers do not produce debug declarations. Important symbols are `ch`, `ch2`, `foo`, `foo2`. Integration is dead declaration pruning; risk is policy changes toward more eager declaration emission.

## `sources/llvm-project/clang/test/DebugInfo/Generic/fake-use-return-line.c`
Purpose: ensures `llvm.fake.use` introduced by extended variable liveness does not steal the return statement’s debug line. Key symbol is `main` and the checked return location after `llvm.fake.use`. Integration is return-line adjustment logic in epilogue generation; risk is any pass or codegen phase treating fake uses like real dominating stores.

## `sources/llvm-project/clang/test/DebugInfo/Generic/file-change.c`
Purpose: checks file changes from `#line` directives are represented with `DILexicalBlockFile`, not lexical blocks. Important symbols are synthetic files `m.c` and `m.h` inside `foo`. Integration is file/line remapping in debug scopes; risk is scope-node overproduction or wrong file nesting.

## `sources/llvm-project/clang/test/DebugInfo/Generic/file-checksum.c`
Purpose: validates `DIFile(checksumkind/checksum)` generation for MD5/SHA1/SHA256/none, and special handling for `#line` directives. Important config is `-gsrc-hash=*`, DWARF5/CodeView modes, and `NOCHECKSUM` vs `CHECKSUM` behaviors. Integration is file hashing in debug metadata; risk is content-hash recalculation or preprocessed-file heuristics changing.

## `sources/llvm-project/clang/test/DebugInfo/Generic/gline-tables-only.c`
Purpose: confirms `line-tables-only` and `line-directives-only` suppress variable/type debug info. Important symbols are examples `global`, `constCharPtrArray`, `struct S`, `enum E`, and local `r/s/e`. Integration is debug-info-kind gating; risk is accidental leakage of richer metadata.

## `sources/llvm-project/clang/test/DebugInfo/Generic/gline-tables-only2.c`
Purpose: complementary check that minimal debug modes still emit compile unit, file, subprogram, and line locations. Key symbol is trivial `main`. Integration is lower-bound metadata contract for reduced debug modes; risk is over-pruning.

## `sources/llvm-project/clang/test/DebugInfo/Generic/global-blocks-lines.c`
Purpose: verifies global block invoke helpers do not get line info on frame-setup stores that exist only for debugging/runtime scaffolding. Important symbols are three global blocks `helloBlock`, `s_helloBlock`, `CP`. Integration is block helper emission and debug-location suppression on synthetic prologue stores; risk is noisy stepping if locations leak back in.

## `sources/llvm-project/clang/test/DebugInfo/Generic/global-constant.c`
Purpose: ensures a referenced internal global constant with address taken is emitted exactly once in debug info with a stack-value constant expression. Important symbols are `static const int i = 1`, `g(&i, i)`, and the single `globals:` entry. Integration is dedup between addressable constant global and constant-value expression emission; risk is duplicate globals or lost constant expression.

## `sources/llvm-project/clang/test/DebugInfo/Generic/imported-entity.cpp`
Purpose: checks `using` declarations produce `DIImportedEntity` entries in the compile unit. Important symbols are `namespace std { class A; }`, `using std::A`, and the CU `imports:` list. Integration is C++ imported-declaration debug metadata; risk is duplicate or missing import entries.

## `sources/llvm-project/clang/test/DebugInfo/Generic/inline-for.c`
Purpose: ensures a `phi` in lowered `for`-condition control flow carries a debug location, here line `0`. Key symbol is `func` and the `land.end` phi. Integration is location assignment on synthesized PHIs/short-circuit CFG; risk is stripped or mis-scoped PHI locations.

## `sources/llvm-project/clang/test/DebugInfo/Generic/label.c`
Purpose: baseline test for emitting `DILabel` and `dbg.label` for an ordinary source label. Important symbols are `f1`, label `top`, and matching line/column in metadata. Integration is label metadata creation; risk is low.

## `sources/llvm-project/clang/test/DebugInfo/Generic/lifetime-debuginfo-1.c`
Purpose: checks lifetime markers in minimal debug modes do not disturb the return statement location. Key symbol is `f` returning `*p`. Integration is lifetime intrinsic insertion vs debug location stability; risk is epilogue line skew.

## `sources/llvm-project/clang/test/DebugInfo/Generic/lifetime-debuginfo-2.c`
Purpose: similar to the prior test, but specifically ensures inserted `lifetime.end` does not move return debug info to the closing brace as if it were a destructor. Key symbols are `test`, branch-local `r`, and final `return res;`. Integration is destructor/end-scope heuristics versus lifetime instrumentation; risk is incorrect end-of-scope attribution.

## `sources/llvm-project/clang/test/DebugInfo/Generic/limited.c`
Purpose: confirms C `-flimit-debug-info` still emits a full definition of a used struct, since C lacks ODR guarantees. Important symbols are `struct foo {}` and pointer `f`. Integration is limited-debug policy differing between C and C++; risk is accidental forward-declaration emission.

## `sources/llvm-project/clang/test/DebugInfo/Generic/line.c`
Purpose: verifies `#line 100` remaps the location on an emitted comparison under minimal debug modes. Key symbol is `f1` and the checked `icmp` location. Integration is preprocessor line remapping in emitted IR debug locs; risk is token/column association drift.

## `sources/llvm-project/clang/test/DebugInfo/Generic/line2.c`
Purpose: ensures no stray branch debug location is attached after the `else` arm’s `bar()+2` sequence. Key symbol is `foo` with the `else` block. Integration is CFG edge location suppression for structured control flow; risk is extra stepping points on synthetic branches.

## `sources/llvm-project/clang/test/DebugInfo/Generic/line3.c`
Purpose: verifies the function `ret void` gets the line of the explicit `return;`, not trailing blank lines or the closing brace. Key symbol is `func`. Integration is epilogue line selection; risk is whitespace-sensitive regressions.

## `sources/llvm-project/clang/test/DebugInfo/Generic/line4.c`
Purpose: checks `-gcolumn-info` actually preserves column distinctions, here on `return c;`. Key symbol is `foo` with a compressed declaration/return layout. Integration is column tracking into `DILocation`; risk is column elision.

## `sources/llvm-project/clang/test/DebugInfo/Generic/lineno-dbginfo.c`
Purpose: verifies a global variable’s debug line number is its source line even when headers are force-included. Important symbol is global `outer`. Integration is global variable source-location attribution; risk is line shifts from preincluded files.

## `sources/llvm-project/clang/test/DebugInfo/Generic/linetable-endscope.c`
Purpose: checks return instructions at function end are assigned to the lexical-scope closing brace when appropriate. Key symbol is `foo(char c)` and the checked store vs `ret` locations. Integration is `FinishFunction()` end-scope logic; risk is debugger stepping at function epilogues.

## `sources/llvm-project/clang/test/DebugInfo/Generic/lto.c`
Purpose: ensures compile units emitted under full or thin LTO are marked `isOptimized: true`. Key config is `-flto` and `-flto=thin`. Integration is compile-unit optimization flag propagation from driver/frontend mode; risk is incorrect CU attributes in LTO pipelines.

## `sources/llvm-project/clang/test/DebugInfo/Generic/macro-info.c`
Purpose: checks macro-expansion-location attribution for globals and functions differs between new and old behavior. Important macros are `GLOBAL`, `DECL_GLOBAL`, `SAME_ORDER`, `SWAP_ORDER`; checked entities are `global`, `global2`, `global3`, `global4`, and `s()`. Integration is macro source-location accounting for declarations spanning reordered macro expansions; risk is very high line sensitivity.

## `sources/llvm-project/clang/test/DebugInfo/Generic/macro.c`
Purpose: end-to-end macro debug-info test for defines, undefs, include nesting, command-line macros, and PCH interaction. Important config is `-debug-info-macro`, header `Inputs/debug-info-macro.h`, and nodes `DIMacro` / `DIMacroFile`. Integration spans preprocessor event capture into `DICompileUnit(macros:)`; risk is ordering fragility and PCH-specific behavior.

## `sources/llvm-project/clang/test/DebugInfo/Generic/matrix-types.c`
Purpose: verifies matrix types are represented as `DICompositeType(tag: DW_TAG_array_type)` with row/column `DISubrange`s and wrapped by typedef/pointer types. Important symbols are `dx2x3_t`, `load_store_double`, and locals `a/b`. Integration is matrix extension type lowering into debug metadata; risk is representation-policy changes.

## `sources/llvm-project/clang/test/DebugInfo/Generic/member.c`
Purpose: smoke test that struct members produce `DW_TAG_member` in emitted debug info. Important symbols are `struct A { int x; } a;`. Integration is minimal member-type emission; risk is negligible.

## `sources/llvm-project/clang/test/DebugInfo/Generic/mips-debug-info-bitfield.c`
Purpose: validates MIPS bitfield member offsets, especially omission of offset for the first field. Key symbols are `struct fields`, members `a/b`, and `DIFlagBitField`. Integration is target-specific bitfield layout into debug metadata; risk is ABI/layout rule changes.

## `sources/llvm-project/clang/test/DebugInfo/Generic/names.c`
Purpose: tests `nameTableKind` selection in `DICompileUnit` for default, GNU pubnames, Apple, and targets without pubnames. Important config is `-gpubnames` and `-ggnu-pubnames`. Integration is compile-unit metadata policy; risk is low but target/tuning dependent.

## `sources/llvm-project/clang/test/DebugInfo/Generic/no-inline-line-tables.c`
Purpose: verifies `-gno-inline-line-tables` adds the LLVM function attribute and prevents `inlinedAt` locations in `main`. Important symbols are `always_inline` `f`, `main`, and attribute `"no-inline-line-tables"`. Integration is frontend flag propagation into IR attributes and debug-location selection; risk is mismatched driver/frontend behavior.

## `sources/llvm-project/clang/test/DebugInfo/Generic/nodebug-attr.c`
Purpose: ensures `__attribute__((nodebug))` removes function debug info cleanly without malformed IR syntax, while callers still carry debug info. Important symbols are `foo` and `bar`. Integration is selective suppression of `!dbg` at function definition level; risk is accidental residual locations or parser-invalid define lines.

## `sources/llvm-project/clang/test/DebugInfo/Generic/null-sanitizer-debug-info-regression.cpp`
Purpose: compile-only regression ensuring null-sanitizer debug annotation does not crash on defaulted-reference constructor args and global initialization. Important symbols are `struct foo` and global `foo(0,0)`. Integration is sanitizer + C++ initialization path robustness; risk is crash recurrence, not semantic mismatch.

## `sources/llvm-project/clang/test/DebugInfo/Generic/nvptx.c`
Purpose: checks NVPTX compile units use `nameTableKind: None`. Key symbol is `f1`. Integration is target-specific CU metadata defaults; risk is minimal.

## `sources/llvm-project/clang/test/DebugInfo/Generic/openmp-prefix-map.c`
Purpose: verifies `-fdebug-prefix-map` also sanitizes OpenMP-generated debug strings, avoiding leaked original paths in outlined-region descriptors. Important symbols are `foo`, `work1/work2/work12`, and pragmas `parallel`, `parallel for`, `target teams`. Integration spans OpenMP outlining plus debug string generation; risk is hidden path leaks in synthesized metadata.

## `sources/llvm-project/clang/test/DebugInfo/Generic/oslog.c`
Purpose: checks synthesized `__os_log_helper_*` helpers get artificial debug subprograms without a source line between file and type, so uniquing is stable. Important symbols are `test_builtin_os_log` and helper `__os_log_helper_1_0_1_4_0`. Integration is builtin lowering creating helper functions with debug info; risk is helper naming or metadata formatting changes.

## `sources/llvm-project/clang/test/DebugInfo/Generic/overloadable-debug.c`
Purpose: validates overloaded C functions get linkage names while non-overloadable K&R-style functions do not. Important symbols are `f1` with `__attribute__((overloadable))` and `f2`. Integration is name mangling into `DISubprogram(linkageName:)`; risk is ABI/mangling policy drift.

## `sources/llvm-project/clang/test/DebugInfo/Generic/packed-struct.c`
Purpose: detailed struct-layout regression covering normal, implicitly packed, and `#pragma pack(1|4)` bitfield-containing structs. Important symbols are `size8*`, `layout0..3`, member offsets/alignments, and IR struct layout types. Integration is record layout plus debug member offset/alignment emission; risk is strong dependence on target ABI and packing rules.

## `sources/llvm-project/clang/test/DebugInfo/Generic/pr52782-stdcall-func-decl.cpp`
Purpose: regression for mangled linkage names on `__stdcall` member declarations in debug info. Important symbols are class `nsICanvasRenderingContextInternal` and method `InitializeWithDrawTarget`. Integration is Windows/GNU mangling exposed through `DISubprogram(linkageName:)`; risk is ABI-specific spelling changes.

## `sources/llvm-project/clang/test/DebugInfo/Generic/preferred-type.cpp`
Purpose: checks `[[clang::preferred_type(E)]]` on a bitfield causes the member debug type to reference the enum type rather than raw `unsigned`. Important symbols are `A::E` and bitfield `b`. Integration is preferred-type attribute lowering into member `baseType`; risk is attribute being ignored in debug-only paths.

## `sources/llvm-project/clang/test/DebugInfo/Generic/preferred_name-chain.cpp`
Purpose: tests `[[clang::preferred_name]]` with chained typedef/alias templates and debugger-tuning-dependent behavior. Important symbols are `Foo<T>`, `BarInt` chain, alias templates `BarBase/BarTmp/Bar`, and locals `varInt/varChar/varFoo*`. Integration is type presentation policy: LLDB keeps typedef chains, GDB prefers canonical template types; risk is consumer-specific heuristics.

## `sources/llvm-project/clang/test/DebugInfo/Generic/preferred_name.cpp`
Purpose: simpler preferred-name test across typedefs and alias templates, again split by LLDB vs GDB behavior. Important symbols are `Foo<T>`, `BarInt`, `BarDouble`, `Bar<short>`, `Bar<char>`, and locals of both canonical and alias types. Integration is debugger-tuning-sensitive type selection for local variable metadata; risk is alias-preference policy churn.

## `sources/llvm-project/clang/test/DebugInfo/Generic/programming-language.c`
Purpose: validates compile-unit language codes for C standards under strict and non-strict DWARF. Important config is `-std=c11/c17`, `-dwarf-version=3/5`, and `-gstrict-dwarf`. Integration is mapping language standard to `DW_LANG_*`; risk is evolving consumer support policy, especially C17 intentionally still mapping to C11 here.

## `sources/llvm-project/clang/test/DebugInfo/Generic/pseudo-probe.cpp`
Purpose: checks `-fpseudo-probe-for-profiling` causes debug subprograms to carry `linkageName`, matching mangled symbols. Important symbol is `foo`. Integration is pseudo-probe mode affecting emitted debug naming richness even in line-tables-only mode; risk is naming policy divergence.

## `sources/llvm-project/clang/test/DebugInfo/Generic/ptrauth-debuginfo.c`
Purpose: verifies pointer-authenticated types are represented with `DW_TAG_LLVM_ptrauth_type` and correct attributes for globals and `__block` locals. Important symbols are `g1`, `ptr`, and fields like `ptrAuthKey`, `ptrAuthIsAddressDiscriminated`, `ptrAuthExtraDiscriminator`. Integration is ptrauth type lowering into debug metadata on Apple and AArch64 Linux; risk is metadata schema evolution.

## `sources/llvm-project/clang/test/DebugInfo/Generic/ranges-base-address.c`
Purpose: checks `-fdebug-ranges-base-address` toggles `rangesBaseAddress: true` in the compile unit. Key symbol is `f1`. Integration is compile-unit feature flag propagation; risk is low.

## `sources/llvm-project/clang/test/DebugInfo/Generic/same-line.c`
Purpose: regression against unintended uniquing of identical temporary debug type nodes built from same-line typedefs. Important symbols are typedefs `foo` and `bar` on one source line. Integration is type-node uniquing during debug-type construction; risk is subtle metadata folding bugs.

## `sources/llvm-project/clang/test/DebugInfo/Generic/scope-file.c`
Purpose: ensures a function emitted from a remapped file does not contaminate the next function’s scope/file association. Important symbols are `f1`, `f2`, and `# 2 "foo.c"`. Integration is subprogram/file scoping after file changes; risk is stale file state across functions.

## `sources/llvm-project/clang/test/DebugInfo/Generic/scope.c`
Purpose: checks lexical blocks are created for same-named loop vars under full debug, but suppressed for `-gmlt`/`line-directives-only`. Important symbols are two `for (int i...)` loops in `main`. Integration is scope construction gated by debug-info kind; risk is over/under-generation of lexical blocks.

## `sources/llvm-project/clang/test/DebugInfo/Generic/slash.c`
Purpose: verifies `-ffile-reproducible` preserves platform-appropriate slash style in `DIFile(filename:)`. Key symbol is trivial `main`, with Windows vs Linux checks. Integration is path normalization policy; risk is host/target separator mismatches.

## `sources/llvm-project/clang/test/DebugInfo/Generic/split-debug-filename.c`
Purpose: checks `splitDebugFilename` is recorded in the compile unit and `.dwo` sections are emitted only where expected. Important config is `-split-dwarf-file`, `-split-dwarf-output`, and object vs `.dwo` inspection. Integration is split DWARF file naming; risk is backend section-placement changes.

## `sources/llvm-project/clang/test/DebugInfo/Generic/split-debug-inlining.c`
Purpose: verifies `-fsplit-dwarf-inlining` controls whether `splitDebugInlining` appears in the compile unit metadata. Important symbol is `f`. Integration is CU-level split-DWARF inlining policy; risk is attribute omission/default handling.

## `sources/llvm-project/clang/test/DebugInfo/Generic/split-debug-output.c`
Purpose: ensures DWARFv4 uses `DW_AT_GNU_dwo_name` and DWARFv5 uses `DW_AT_dwo_name` for split debug outputs. Key symbol is `f`. Integration is backend DWARF version differences; risk is emission spelling drift.

## `sources/llvm-project/clang/test/DebugInfo/Generic/split-debug-single-file.c`
Purpose: checks the difference between single-file `.dwo` section embedding and separate-output split DWARF. Important config is presence or absence of `-split-dwarf-output`. Integration is object section placement policy; risk is backend mode confusion.

## `sources/llvm-project/clang/test/DebugInfo/Generic/static-const-fp.c`
Purpose: validates referenced static floating-point constants are emitted as constant-value debug expressions when representable, with long-double target-size exceptions. Important symbols are `hVal`, `fVal`, `dVal`, `ldVal`, and target-specific `CHECK-LDlg/CHECK-LDsm`. Integration is constant folding into `DIGlobalVariableExpression` by FP bit pattern; risk is target FP format/size dependence.

## `sources/llvm-project/clang/test/DebugInfo/Generic/static.c`
Purpose: ensures a function-local static produces an internal global with matching debug metadata. Important symbols are `f` and static local `xyzzy`. Integration is lowering of local statics into global storage with `DIGlobalVariableExpression`; risk is naming or scoping mismatch.

## `sources/llvm-project/clang/test/DebugInfo/Generic/switch-fallthrough.c`
Purpose: checks branch locations around a `switch` fallthrough/default boundary stay attached to the right case line. Important symbol is `test(int num)` with `case 10:` and checked `LOC`. Integration is switch lowering with fallthrough and standalone debug; risk is CFG restructuring altering branch placement.

## `sources/llvm-project/clang/test/DebugInfo/Generic/sysroot-sdk.c`
Purpose: verifies `sysroot` and derived `sdk` fields are present only under LLDB tuning. Important config is `-isysroot /CLANG_SYSROOT/MacOSX.sdk` and `-debugger-tuning=lldb|gdb`. Integration is debugger-specific compile-unit metadata enrichment; risk is tuning-policy changes.

## `sources/llvm-project/clang/test/DebugInfo/Generic/thinlto-split-dwarf.c`
Purpose: ensures ThinLTO object generation with split DWARF keeps only the `dwo_name` in the native object while subprograms live in the `.dwo`. Important config is the two-stage `llvm-lto2` flow, `-fthinlto-index`, and DWARFv4/v5 checks. Integration spans ThinLTO import/indexing with split debug output placement; risk is pipeline-sensitive.

## `sources/llvm-project/clang/test/DebugInfo/Generic/typedef.c`
Purpose: verifies typedef source location comes from the header named by `#line`, not the including file. Important symbol is `MyType` from `b.h`. Integration is typedef file/line attribution through line markers; risk is remapping errors.

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-debuglog-return.c`
Purpose: checks the UBSan nonnull-return handler call in a function epilogue carries a debug location, and that the final `ret` shares it. Important symbol is `allocate` with `returns_nonnull`. Integration is sanitizer epilogue instrumentation under line-tables-only; risk is missing or mismatched epilogue locations.

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-function-debuginfo.c`
Purpose: validates `-fsanitize=function` debug annotation for both unprototyped and prototyped function-pointer calls. Important symbols are `call_no_prototype`, `call_prototype`, `!func_sanitize` metadata payloads, and artificial inline frame `__ubsan_check_function`. Integration spans sanitizer signature checks and debug metadata attachment; risk is magic constants and exact control-flow shape.

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-debugloc.c`
Purpose: checks trap calls created by sanitizer merging retain sensible debug locations: merged optimized traps use line `0`, unmerged `optnone` traps preserve distinct inlined-at source sites. Important symbols are `foo` and `bar`. Integration is optimizer trap merging plus artificial debug frames; risk is pass-order sensitivity.

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-add-overflow.c`
Purpose: verifies signed and unsigned add-overflow traps are annotated with artificial trap-message subprograms, with detailed vs basic reason modes. Important symbols are `sadd_overflow`, `add_overflow`, and `-fsanitize-debug-trap-reasons=basic`. Integration is UBSan trap reason naming in debug info; risk is message string churn.

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-alignment-assumption.c`
Purpose: checks alignment-assumption violations trap with reason code `23` and an artificial subprogram named accordingly. Important symbols are `get_int` with `assume_aligned(16)` and `retrieve_int`. Integration is attribute-driven UBSan instrumentation plus debug reason annotation; risk is reason-code or message naming changes.

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-builtin-unreachable.c`
Purpose: validates `__builtin_unreachable()` under UBSan emits trap reason `1` with the expected artificial message frame. Key symbol is `call_builtin_unreachable`. Integration is sanitizer lowering for unreachable; risk is exact message text.

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-cfi-check-fail.c`
Purpose: checks an invalid CFI indirect call traps with reason `2` and message `Control flow integrity check failed`. Important symbols are `fp_t`, `good`, `bad`, and `cfi_trigger`. Integration is CFI trap-mode annotation into debug info; risk is exact message/subprogram naming.

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-crash.cpp`
Purpose: negative regression documenting that some prologue-inserted null sanitizer traps still lack artificial trap-message debug frames. Important symbols are `Foo::target` and `caller`. Integration is a known limitation around early-prologue instrumentation; study note: this file is intentionally asserting absence of `__clang_trap_msg`.

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-div-rem-overflow.c`
Purpose: checks division/remainder overflow traps use reason `3` and the matching artificial message subprogram. Key symbol is `div_rem_overflow`. Integration is signed-overflow sanitizer trap annotation; risk is message naming drift.

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-dynamic-type-cache-miss.cpp`
Purpose: validates vptr sanitizer dynamic-type cache miss traps carry reason `4` and the long explanatory trap-message frame. Important symbols are classes `A`, `B`, and `dynamic_type_cache_miss`. Integration is C++ dynamic type checking plus debug reason annotation; risk is string brittleness.

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-flag.c`
Purpose: feature-flag matrix for trap-reason annotation defaults, `detailed`, `basic`, and `none`. Important symbol is `add_overflow`, with `ANNOTATE/DETAILED/BASIC/NO-ANNOTATE` expectations. Integration is frontend option parsing to debug trap-message emission; risk is default-policy changes.

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-float-cast-overflow.c`
Purpose: checks float-to-int cast overflow traps use reason `5` and the corresponding artificial message frame. Key symbol is `float_cast_overflow`. Integration is UBSan float-cast instrumentation plus debug annotation; risk is message-text stability.

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-function-type-mismatch.c`
Purpose: validates function-type mismatch traps use reason `6` and emit the expected artificial message frame. Important symbols are `target`, `function_type_mismatch`, and casted `fp_int`. Integration is sanitizer function-call signature checking; risk is message naming.

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-implicit-conversion.c`
Purpose: checks implicit integer conversion overflow/loss traps use reason `7`. Key symbols are global `big` and `implicit_conversion`. Integration is implicit-conversion sanitizer plus trap-message debug info; risk is wording changes.

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-invalid-builtin.c`
Purpose: validates invalid builtin usage (`__builtin_clz(0)`-style condition) traps with reason `8` and message metadata. Key symbol is `invalid_builtin`. Integration is builtin sanitizer lowering; risk is exact builtin-check semantics.

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-load-invalid-value.c`
Purpose: checks invalid-value loads (`bool` from arbitrary byte) trap with reason `10`. Important symbols are `bad_byte` and `load_invalid_value`. Integration is type-sanitizer instrumentation and debug reason annotation; risk is message wording.

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-missing-return.cpp`
Purpose: validates missing-return traps use reason `11` and the corresponding artificial message frame. Key symbol is `missing_return`. Integration is C++/C return sanitizer lowering; risk is epilogue instrumentation placement.

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-mul-overflow.c`
Purpose: analogous to add/sub tests but for signed and unsigned multiplication overflow, with detailed and basic message modes. Important symbols are `smul_overflow` and `mul_overflow`, both reason code `12`. Integration is UBSan trap reason naming; risk is message-text churn.

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-negate-overflow.c`
Purpose: checks integer negation overflow traps use reason `13` and appropriate artificial message metadata. Key symbol is `negate_overflow`. Integration is signed-overflow sanitizer; risk is small.

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-nonnull-arg.c`
Purpose: validates `nonnull` attribute argument violations trap with reason `16`. Important symbols are `nonnull_arg` and `trigger_nonnull_arg`. Integration is attribute-based argument checking plus debug annotation; risk is message wording.

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-nonnull-return.c`
Purpose: checks `returns_nonnull` violations trap with reason `17` and matching message frame. Key symbol is `must_return_nonnull`. Integration is attribute-based return checking; risk is epilogue placement/message text.

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-nullability-arg.c`
Purpose: validates `_Nonnull` argument violations trap with reason `14`. Important symbols are `nullability_arg` and `trigger_nullability_arg`. Integration is nullability sanitizer debug annotation; risk is wording stability.

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-nullability-return.c`
Purpose: checks `_Nonnull` return violations trap with reason `15`. Key symbol is `nullability_return`. Integration is nullability return checking; risk is exact artificial message naming.

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-out-of-bounds.c`
Purpose: validates array-bounds traps use reason `18` and the expected artificial message frame. Key symbol is `out_of_bounds`. Integration is array-bounds UBSan lowering; risk is low.

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-pointer-overflow.c`
Purpose: checks pointer-arithmetic overflow traps use reason `19` and matching message metadata. Important symbols are `pointer_overflow`, `buf`, and large `n`. Integration is pointer-overflow sanitizer debug annotation; risk is message wording.

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-shift-out-of-bounds.c`
Purpose: validates shift exponent overflow traps use reason `20` and the expected message frame. Key symbol is `shift_out_of_bounds`. Integration is shift sanitizer lowering; risk is small.

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-sub-overflow.c`
Purpose: multiplication/addition companion for subtraction overflow, checking detailed vs basic trap-message modes with reason `21`. Important symbols are `ssub_overflow` and `sub_overflow`. Integration is same UBSan reason-annotation pipeline; risk is string churn.

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-type-mismatch.c`
Purpose: checks alignment/null/object-size type-mismatch traps use reason `22` and expected artificial message. Key symbol is `type_mismatch(int *p)`. Integration is general type-mismatch UBSan instrumentation; risk is message wording.

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-vla-bound-not-positive.c`
Purpose: validates VLA bound violations trap with reason `24` and corresponding message metadata. Important symbols are global `n` and `vla_bound_not_positive`. Integration is VLA sanitizer lowering plus debug annotation; risk is low.

## `sources/llvm-project/clang/test/DebugInfo/Generic/unique-internal-linkage-names-dwarf.c`
Purpose: checks `-funique-internal-linkage-names` appends module-hash suffixes to internal C symbols and exposes them as `linkageName` in debug info. Important symbols are internal `glob`, `foo`, `bar`, and `baz`. Integration is symbol uniquing plus DWARF linkage-name emission; risk is mangling/hash format dependence.

## `sources/llvm-project/clang/test/DebugInfo/Generic/unique-internal-linkage-names-dwarf.cpp`
Purpose: C++ counterpart covering ordinary `static`, anonymous-namespace, and `extern "C"` internal-linkage symbols. Important symbols are `glob_foo/foo`, `glob_bar/bar`, `glob_zip/zip`. Integration is unique internal naming across C++ linkage models; risk is mangling/hash suffix format.

## `sources/llvm-project/clang/test/DebugInfo/Generic/unsigned-promotion-debuginfo.c`
Purpose: checks sanitizer debug annotation around unsigned-short multiplication promotion, distinguishing signed-overflow instrumentation from unsigned-overflow non-instrumentation. Important symbols are globals `si/sj/sk`, function `testshortmul`, and artificial frame `__ubsan_check_mul_overflow`. Integration is integer-promotion semantics feeding sanitizer insertion and debug locs; risk is optimizer/promotions changing IR shape.

## `sources/llvm-project/clang/test/DebugInfo/Generic/unused-types.c`
Purpose: verifies `-debug-info-kind=unused-types` retains otherwise unused typedef/struct/enum/union metadata at TU and local scope, while normal limited mode does not. Important symbols are `my_int`, `foo`, `bar`, `baz`, local `y/z/w`, and negative declarations `unused_*`. Integration is retained-types population and declaration pruning; risk is over-retention or leaks in limited mode.

## `sources/llvm-project/clang/test/DebugInfo/Generic/unused-types.cpp`
Purpose: C++ analog for unused typedef/class/enum-class retention under `unused-types`. Important symbols are alias `foo`, class `bar`, enum class `baz`, local class `y`, local enum class `z`, and negative `unused_*` declarations. Integration is retained-types policy in C++; risk is similar to the C variant.

## `sources/llvm-project/clang/test/DebugInfo/Generic/unused_nested_enump.cpp`
Purpose: checks `unused-types` also retains an unused anonymous nested enum inside a used struct, but limited mode does not. Important symbols are `Type`, nested enumerator `Unused`, and local `t`. Integration is nested-type retention tied to enclosing used types; risk is subtle retention-policy bugs.

## `sources/llvm-project/clang/test/DebugInfo/Generic/variables.c`
Purpose: baseline test for global variable line numbers, string-literal array type emission, and local variable ordering in function debug metadata. Important symbols are global `global`, function `s`, params `p/q`, and local `r`. Integration is ordinary variable/type debug emission; risk is mostly source-line sensitivity.

## `sources/llvm-project/clang/test/DebugInfo/Generic/vector-bool.c`
Purpose: verifies `_Bool` ext-vector types are represented as vector arrays with bit-sized semantics on x86. Important symbol is `bool512`. Integration is vector-type debug lowering and bool base-type choice; risk is target representation differences.

## `sources/llvm-project/clang/test/DebugInfo/Generic/vector.c`
Purpose: ensures standard vector-size types become `DW_TAG_array_type` with `DIFlagVector`. Key symbol is `v4si`. Integration is vector extension type lowering; risk is low.

## `sources/llvm-project/clang/test/DebugInfo/Generic/version-coff.c`
Purpose: checks the LLVM IR module flag `Debug Info Version = 3` is present for Windows COFF builds. Key symbol is trivial `main`. Integration is module-flag emission even with/without `-g`; risk is low.

## `sources/llvm-project/clang/test/DebugInfo/Generic/version.c`
Purpose: non-Windows counterpart confirming the debug info version module flag appears only when debug info is emitted. Key symbol is `main`. Integration is module-flag emission gating; risk is minimal.

## `sources/llvm-project/clang/test/DebugInfo/Generic/versioned-language.c`
Purpose: tests DWARFv6 `sourceLanguageName` / `sourceLanguageVersion` emission for C standards, while DWARFv5 omits them. Important config is `-dwarf-version=6` with `-std=c89/c99/c17/c23/c2y`. Integration is new CU metadata fields for language versioning; risk is future standards/version-number updates.

## `sources/llvm-project/clang/test/DebugInfo/Generic/vla.c`
Purpose: checks VLA debug info introduces an artificial size local (`__vla_expr0`) and uses it in a `DISubrange(count:)`. Important symbols are `testVLAwithSize`, local `vla`, and artificial variable `__vla_expr0`. Integration is dynamic array size modeling in debug metadata; risk is artificial-name or range encoding changes.

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/agg.c`
Purpose: validates key-instruction `atomGroup/atomRank` annotations for aggregate copies, vector element assignment, matrix element assignment, and return. Important symbols are `Struct`, vector `c`, matrix `m`, and function `fun`. Integration is key-instruction grouping over multi-instruction source actions; risk is exact grouping policy churn.

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/array-cookie.cpp`
Purpose: ensures array-cookie stores in `new a[2]` are not treated as key instructions; only the plain source line location matters. Important symbols are `struct a` and `b()`. Integration is key-instruction filtering for ABI bookkeeping; risk is false stepping points if cookie stores become key.

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/asm.c`
Purpose: checks inline-asm call/result-store pairs are annotated as distinct key instruction atoms on AArch64 LS64. Important symbols are `load`, `load2`, inline asm `"ld64b $0,[$1]"`, and the `keyInstructions: true` subprogram flag. Integration is key-instruction support for inline asm plus `!srcloc`; risk is backend-dependent IR formatting.

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/assign-scalar.c`
Purpose: exhaustive scalar-assignment key-instruction test covering plain assignment, chained assignment, compound assignment, inc/dec, comma operator, and grouped loads/stores. Important globals are `g/h/i` and atom groups `1..12` in `fun()`. Integration is source-atom grouping policy for expression trees; risk is substantial because many exact group/rank choices are policy-sensitive.

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/atomic.c`
Purpose: validates key-instruction annotations for many atomic builtins and compare-exchange expansion sequences. Important symbols are `_Atomic unsigned int x`, `y`, `__c11_atomic_*`, `__atomic_*`, and the many `LINE*_G*R*` checks. Integration spans frontend builtin lowering and key-instruction grouping over multi-step atomic protocols; risk is very high due to exact IR expansion details.

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/bitfield.cpp`
Purpose: checks bitfield assignment codegen gets key-instruction ranks on the bitfield compose/store pair. Important symbols are `struct S { int a:3; }` and `foo(int x, S s)`. Integration is a special record-assignment lowering path; risk is bitfield codegen changes.

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/builtin.c`
Purpose: exercises key-instruction grouping for many builtins: stack allocation, matrix store, memory intrinsics, and value-truncating memset. Important symbols are `__builtin_alloca*`, matrix `mat`, arrays `f4/f8`, global `v`, and atom groups `1..16`. Integration is builtin lowering with grouped backup vs primary instructions; risk is intrinsic selection/canonicalization changes.

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/cast.c`
Purpose: verifies when a cast is a key-instruction backup, its operand load joins the same atom group. Important symbols are global `g` and local `int a = g;`. Integration is key-instruction ranking across load-cast-store chains; risk is ranking policy drift.

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/coerced-packed.c`
Purpose: checks aggregate return coercion to packed integer payload (`i40`) still gets call/store key-instruction grouping. Important symbols are packed struct `S`, `getS`, and `f()`. Integration is ABI coercion handling in key-instruction annotation; risk is target ABI dependence.

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/coerced-ptr.c`
Purpose: validates coerced pointer-valued aggregate returns on Windows x64 annotate call, `inttoptr`, and field store as one source atom. Important symbols are `Ptr`, `getPtr`, and `f()`. Integration is ABI coercion plus reconstruction of aggregate fields; risk is target ABI/canonicalization changes.

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/coerced-through-memory.c`
Purpose: checks returns coerced through a temporary memory buffer annotate the user-visible memcpy but not the intermediate temporary store. Important symbols are struct `S`, `getS`, and `tmp.coerce`. Integration is ABI lowering with copy-through-memory and key-instruction filtering; risk is backend ABI changes.

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/coerced.c`
Purpose: baseline aggregate coercion tests for multi-field pointer structs and single-field integer structs. Important symbols are `Struct`, `Int`, `get`, `getInt`, `test`, and `test2`. Integration is key-instruction grouping over `extractvalue` + stores or direct scalar coercion; risk is ABI-dependent IR changes.

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/complex.c`
Purpose: broad key-instruction test for `_Complex float` loads/stores and arithmetic, including libcall-backed division/multiplication paths and C-only real/complex compound ops. Important symbols are globals `ci/f` and function `test`. Integration is complex arithmetic lowering with source-atom grouping over paired real/imag operations and PHIs; risk is very high because control-flow and libcall lowering can shift.

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/coro-dwarf-key-instrs.cpp`
Purpose: ensures coroutine functions do not advertise `keyInstructions: true`, as coroutine instrumentation is not yet supported. Important symbols are coroutine `f_coro`, promise scaffolding, and move/copy-only types. Integration is an explicit exclusion in debug-info emission for coroutines; risk is future coroutine support changing this contract.

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/do.c`
Purpose: checks key-instruction grouping for `do { } while (--A);`, splitting decrement, compare, and branch into separate atoms. Important symbol is `a(int A)`. Integration is loop-control annotation policy; study note: comments flag open design questions, so this file documents current behavior more than an obviously final one.

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/flag.cpp`
Purpose: tests the `-gkey-instructions` driver/UI contract, default enablement policy, and smoke-tests the resulting IR markers. Important config is `-gdwarf`, optimization levels, language modes, `-gno-key-instructions`, and help output. Integration spans driver option parsing and frontend defaulting rules; risk is policy churn rather than codegen bugs.

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/for-range.cpp`
Purpose: validates key-instruction grouping across range-for lowering, including setup stores, condition compare/branch, body-to-inc branch, increment pointer update, and corner cases with `if`/`break`. Important symbols are `Range`, globals `r`, and functions `a/b/c`. Integration is desugared range-for CFG annotation; risk is precise atom assignment changing with loop-lowering policy.

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/for.c`
Purpose: similar to the range-for test but for classic `for` loops, covering init, cond compare, cond branch, body branch, increment, empty conditions, `continue`, and `break`. Important symbols are functions `a` through `g`, globals `x/i`, and helper `ee`. Integration is source-atom grouping for conventional loop CFG; risk is high because multiple comments note unsettled policy decisions.

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/goto.c`
Purpose: checks direct and indirect `goto` branches get key-instruction annotations. Important symbols are labels `dst1/dst2/dst3`, local label pointer `ptr`, and `test_goto`. Integration is control-transfer annotation for non-structured jumps; risk is low but sensitive to indirect-goto lowering.
