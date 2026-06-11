## `sources/llvm-project/clang/test/Misc/reduced-diags-macros-backtrace.cpp`
Macro-backtrace regression test for `-fmacro-backtrace-limit`; key macros `F/G/ADD/LEVEL1..4` create nested expansion ending in undeclared `p`/`b`. Depends on `clang_cc1` and `FileCheck`; integration role is validating full vs elided macro notes. Risk/study: line-sensitive golden output and exact skip-note wording are brittle.

## `sources/llvm-project/clang/test/Misc/reduced-diags-macros.cpp`
Tests reduced diagnostics around macro uses without long expansion traces; macros `NO_INITIATION`, `NO_DEFINITION`, `SWAP_ARGU`, `APPLY` trigger uninitialized-use, undeclared identifier, and invalid-operand errors. Uses `FileCheck` strict whitespace; role is frontend diagnostic UX coverage. Risk/study: caret/range locations are tightly coupled to macro layout.

## `sources/llvm-project/clang/test/Misc/remap-file.c`
CLI test for `-remap-file` on existing source, nonexistent source, and remapped header paths. No real program logic; depends on `clang_cc1` path remapping and warning location reporting. Risk/study: path spelling and platform separator handling are the real subject.

## `sources/llvm-project/clang/test/Misc/serialized-diags-bcanalyzer.c`
Minimal serialized-diagnostics format smoke test: compile with `--serialize-diagnostics`, then verify bitcode stream type via `llvm-bcanalyzer`. No symbols; role is binary-format identification coverage. Risk/study: only checks container tag, not payload semantics.

## `sources/llvm-project/clang/test/Misc/serialized-diags-driver.c`
Ensures driver-emitted and CC1-emitted diagnostics coexist in one serialized file; code intentionally triggers `-Wuninitialized` while command line triggers unknown warning option. Depends on `c-index-test -read-diagnostics`; role is driver/frontend aggregation coverage. Risk/study: warning counts and message ordering must stay stable.

## `sources/llvm-project/clang/test/Misc/serialized-diags-empty-filename.c`
Regression for serialized diagnostics when preprocessor filename is empty (`# 1 "" 1`); invalid declaration forces an error. Depends on diagnostic reader preserving blank filename fields. Risk/study: edge case is metadata encoding, not parsing of source.

## `sources/llvm-project/clang/test/Misc/serialized-diags-frontend.c`
Frontend-only serialized diagnostic test: unknown warning option `-Wblahblah` should serialize and deserialize cleanly. No code symbols beyond empty TU. Risk/study: covers non-driver warning path with a single diagnostic count.

## `sources/llvm-project/clang/test/Misc/serialized-diags-no-category.c`
Checks serialized handling of fatal/error diagnostics lacking categories under `-ferror-limit=1`; two `#error`s create one emitted error plus count metadata. Role is category-nullability coverage. Risk/study: exact count semantics depend on serializer behavior under early termination.

## `sources/llvm-project/clang/test/Misc/serialized-diags-no-issue.c`
No-issue control for diagnostic serialization; simple declaration should produce zero diagnostics after round-trip. Role is ensuring empty diagnostic streams are valid. Risk/study: useful baseline when serializer changes accidentally emit spurious records.

## `sources/llvm-project/clang/test/Misc/serialized-diags-really-long-text.cpp`
Stress test for very long diagnostic text during template instantiation notes; `AReallyLoooo...Name` and recursive `MyTS` force long messages. Depends on serialized diagnostics not crashing or truncating badly. Risk/study: payload size/pathological formatting, not semantic correctness.

## `sources/llvm-project/clang/test/Misc/serialized-diags-single-issue.c`
Single-warning and multi-source serialized-diagnostic regression; uninitialized `voodoo` yields warning, note, range, and fixit, then repeated via `%s %s`. Role is validating one-record and duplicate-source aggregation. Risk/study: fixit coordinates and duplicate counts are exact golden data.

## `sources/llvm-project/clang/test/Misc/serialized-diags-stable.c`
Stability test for reading freshly-produced and checked-in `.dia` files; code emits one return-type warning plus one redefinition error/note pair. Depends on `c-index-test` output remaining compatible across versions. Risk/study: intended to catch ABI/schema drift in serialized diagnostics.

## `sources/llvm-project/clang/test/Misc/serialized-diags-unknown-argument.c`
Negative-path test: unknown cc1 argument should still serialize diagnostics file emission path safely enough to report error. No code symbols. Risk/study: verifies argument parsing errors participate in serialization.

## `sources/llvm-project/clang/test/Misc/serialized-diags-unknown-target.c`
Like the prior file, but for invalid `-triple`; ensures target-selection errors serialize predictably. No source semantics beyond command-line handling. Risk/study: exact message text and end-of-line anchor matter.

## `sources/llvm-project/clang/test/Misc/serialized-diags.c`
Comprehensive serialized-diagnostics fixture covering warnings, errors, notes, fixits, macro expansion, include-stack notes, and empty-fixit warnings. Important symbols are `voodoo`, `dragon`, `baz/qux`, macro `false`, included `serialized-diags.h`. Risk/study: broad integration test for ranges/fixits; very line-sensitive.

## `sources/llvm-project/clang/test/Misc/serialized-diags.h`
Intentionally broken included header defining `char *badStr = 1;` to force include-origin diagnostics in the parent test. Role is cross-file source-location coverage. Risk/study: do not “fix” it; the bug is required.

## `sources/llvm-project/clang/test/Misc/show-diag-options.c`
Tests diagnostic-option/category rendering knobs: `-fno-diagnostics-show-option`, `-Werror`, `-pedantic`, and category display modes. Symbol `test` with `if (x = y)` triggers `-Wparentheses`; C89 comments trigger `-Wcomment`. Risk/study: output formatting matrix, not semantics, is the contract.

## `sources/llvm-project/clang/test/Misc/sloc-usage.cpp`
`#pragma clang __debug sloc_usage` test for source-location address-space accounting with direct include, repeated include, macros, and builtins. Uses `FOO` and `EQUALS` from included headers. Risk/study: percentages/byte counts can shift with AST/source-manager changes.

## `sources/llvm-project/clang/test/Misc/tabstop.c`
Tests `-ftabstop` impact on rendered source lines and fixit caret alignment; invalid `-ftabstop 101` should warn and fall back. Important symbols are tab-indented pointer initializers and `f()` expressions. Risk/study: whitespace exactness is the whole test.

## `sources/llvm-project/clang/test/Misc/target-invalid-cpu-note/aarch64.c`
Golden list test for AArch64 invalid `-target-cpu` / `-tune-cpu` notes. No code symbols; depends on target parser enumerating CPUs in exact order. Risk/study: backend CPU table churn will require updates.

## `sources/llvm-project/clang/test/Misc/target-invalid-cpu-note/amdgcn.c`
AMDGPU invalid CPU diagnostic inventory test. Role is keeping `amdgcn` CPU names surfaced in frontend error notes. Risk/study: very sensitive to target-feature database edits.

## `sources/llvm-project/clang/test/Misc/target-invalid-cpu-note/arm.c`
ARM invalid CPU note coverage for many legacy and modern names. No source semantics; integration is target parser to diagnostic printer. Risk/study: alias additions/removals reorder output.

## `sources/llvm-project/clang/test/Misc/target-invalid-cpu-note/avr.c`
Large AVR CPU-name inventory test. Role is validating exhaustive frontend exposure of device aliases. Risk/study: especially brittle because the value list is long and strictly checked.

## `sources/llvm-project/clang/test/Misc/target-invalid-cpu-note/bpf.c`
BPF invalid CPU note test; expected CPUs are just `generic`, `v1..v4`, `probe`. Minimal scope, but important for frontend/backend agreement. Risk/study: small list makes accidental regressions obvious.

## `sources/llvm-project/clang/test/Misc/target-invalid-cpu-note/hexagon.c`
Hexagon invalid CPU diagnostic coverage; checks enumerated versions `v5` through `v79`. No symbols. Risk/study: output order stability.

## `sources/llvm-project/clang/test/Misc/target-invalid-cpu-note/lanai.c`
Lanai invalid CPU note regression; only valid value `v11` is expected. Role is trivial target coverage. Risk/study: catches accidental removal of note emission.

## `sources/llvm-project/clang/test/Misc/target-invalid-cpu-note/mips.c`
MIPS invalid CPU note inventory test across ISA revisions and vendor cores. No code logic. Risk/study: exact list documents frontend-visible CPU aliases.

## `sources/llvm-project/clang/test/Misc/target-invalid-cpu-note/nvptx.c`
NVPTX invalid CPU list test, including `sm_*` and AMDGPU/offload-related names surfaced by shared target code. Uses implicit-check-not to avoid stray alphanumerics. Risk/study: wide list couples frontend diagnostics to backend target registry.

## `sources/llvm-project/clang/test/Misc/target-invalid-cpu-note/powerpc.c`
PowerPC invalid CPU note inventory. Role is exposing aliases like `pwr*`, `power*`, and generic triples in errors. Risk/study: duplicates/aliases are intentional and checked.

## `sources/llvm-project/clang/test/Misc/target-invalid-cpu-note/r600.c`
R600 invalid CPU diagnostic list. Minimal frontend/target-parser coverage. Risk/study: backend naming churn.

## `sources/llvm-project/clang/test/Misc/target-invalid-cpu-note/riscv.c`
RISC-V invalid CPU and tune-CPU coverage for both `riscv32` and `riscv64`; also verifies tune-only aliases like `generic-ooo`. Role is richer than most CPU-note tests because it checks separate valid-name sets. Risk/study: any tuning-model update changes goldens.

## `sources/llvm-project/clang/test/Misc/target-invalid-cpu-note/sparc.c`
SPARC/SPARCV9 invalid CPU list coverage. No symbols; role is validating architecture-specific filtering by triple. Risk/study: note lists differ between `sparc` and `sparcv9`.

## `sources/llvm-project/clang/test/Misc/target-invalid-cpu-note/systemz.c`
SystemZ invalid CPU note inventory for `arch8`..`arch15` and `z10`..`z17`. Role is documentation and regression protection. Risk/study: version additions require golden maintenance.

## `sources/llvm-project/clang/test/Misc/target-invalid-cpu-note/wasm.c`
WebAssembly invalid CPU note test; only `mvp`, `bleeding-edge`, `generic` should print. Minimal but important for target parser output. Risk/study: tiny list catches unintended renames.

## `sources/llvm-project/clang/test/Misc/target-invalid-cpu-note/x86.c`
Large x86/x86_64 invalid CPU and tune-CPU inventory test. No code semantics; integration is target parser alias exposure across 32/64-bit and tuning modes. Risk/study: one of the most churn-prone diagnostics due to new Intel/AMD CPUs.

## `sources/llvm-project/clang/test/Misc/target-parser.c`
Tiny sanity test that invalid ARM CPU still produces the generic unknown-CPU error. Role is broad target-parser smoke coverage without list checking. Risk/study: useful when fuller CPU-note tests are too specific.

## `sources/llvm-project/clang/test/Misc/time-passes.c`
Tests `-ftime-report`, per-pass/per-run variants, JSON timers, redirected info output, and `-stats-file-timers`. Symbol `foo` just ensures some optimization passes run. Risk/study: depends on pass manager naming (`InstCombinePass`) and report schema keys.

## `sources/llvm-project/clang/test/Misc/unnecessary-elipses.cpp`
Checks line-wrapping heuristics for diagnostics so ellipses appear only when needed under `-fmessage-length=80`. Long string literals are the fixtures. Risk/study: formatting-only test; whitespace exactness matters more than C++ semantics.

## `sources/llvm-project/clang/test/Misc/unprintable.c`
Tests escaping/rendering of unprintable and invalid Unicode bytes in diagnostics, including comments, literals, NBSP, and wrapped long strings. No meaningful runtime symbols. Risk/study: guards against crashes and incorrect display normalization.

## `sources/llvm-project/clang/test/Misc/verify.c`
Exerciser for `-verify` comment matching modes: exact text, regex, anchors, and note counts against incomplete `struct s`. Important config is `expected-error`, `expected-error-re`, and `expected-note`. Risk/study: this is infrastructure for many other tests, not language behavior itself.

## `sources/llvm-project/clang/test/Misc/warn-in-system-header.c`
Verifies `-verify` can still expect a warning originating in a system header included via `-isystem`. Depends on companion header with `#warning`. Risk/study: source locations must resolve to the header, not caller.

## `sources/llvm-project/clang/test/Misc/warn-in-system-header.h`
Single-purpose system-header fixture containing `#warning the cake is a lie`. No symbols; role is diagnostic-origin source. Risk/study: blank lines shift expected line numbers.

## `sources/llvm-project/clang/test/Misc/warn-in-system-macro-def.c`
Tests warning attribution through system macro definitions: local `isnan` macro, system-header `ISNAN` alias, and `-Wdouble-promotion`. Role is ensuring expansion notes mention both macros even with system-header suppression rules. Risk/study: Apple triple and diagnostic wording are relevant.

## `sources/llvm-project/clang/test/Misc/warn-in-system-macro-def.c.inc`
Declares `__isnan*` overloads and macro `#define ISNAN isnan`; fixture only. Integration role is supplying a “system” macro layer. Risk/study: keep definitions minimal so warning comes from expansion path, not declarations.

## `sources/llvm-project/clang/test/Misc/warn-sysheader.cpp`
Matrix test for `-Wsystem-headers` plus `-Werror`/`-Werror=<group>` behavior using a self-including file marked `#pragma clang system_header`. Symbols `f` and `#warning` produce ordinary/custom diagnostics. Risk/study: expected diagnostics vary by macro `A`..`E`, so line stability matters.

## `sources/llvm-project/clang/test/Misc/warning-flags-enabled.c`
`diagtool show-enabled` coverage for default warnings, level markers, subgroup enablement (`-Wenum-conversion`, `-Wshift-op-parentheses`), and `-Werror`/fatal display. No code symbols beyond the file-as-input handle. Risk/study: warning-group taxonomy changes will break goldens.

## `sources/llvm-project/clang/test/Misc/warning-flags-tree.c`
`diagtool tree` regression for diagnostic-group hierarchy, including internal diagnostics and unimplemented flag families like `-Wstrict-aliasing=*`. Role is documenting tree shape and flags-only filtering. Risk/study: hierarchy edits or renames are externally visible here.

## `sources/llvm-project/clang/test/Misc/warning-flags.c`
Golden inventory of warnings lacking `-W` flags and count of `-Wpedantic`-only diagnostics. No code symbols; integration is `diagtool list-warnings`. Risk/study: this file is policy enforcement, so additions must intentionally shrink/maintain the list.

## `sources/llvm-project/clang/test/Misc/warning-suppression-mappings-pragmas.cpp`
Precedence test: warning-suppression mapping should suppress one `format_err(x)` call, but pragma push/warning must re-enable the warning for the next call. Important symbol is `format_err` with `__format__` attribute. Risk/study: validates diagnostic-state stack semantics over mapping files.

## `sources/llvm-project/clang/test/Misc/warning-suppression-mappings.cpp`
Covers missing mapping-file errors, no-op behavior when warnings are disabled, suppression of `-Wformat=2` in one location, and unsuppressed warnings under altered `#line` filename. Key symbols `foo`, `bar`, `format_err`. Risk/study: mapping likely keys off file paths, so `#line` is important.

## `sources/llvm-project/clang/test/Misc/warning-wall.c`
`diagtool tree -Wall` golden for the `-Wall` warning-group subtree. No source symbols; role is documenting user-visible warning composition. Risk/study: any regrouping of warnings under `-Wall` requires synchronized updates.

## `sources/llvm-project/clang/test/Misc/win32-elf.c`
Driver smoke test for `-target x86_64-pc-win32-elf`, plus `-g -###` expecting DWARF debug info emission. No code symbols. Risk/study: target acceptance and debug-format defaults are the subject.

## `sources/llvm-project/clang/test/Misc/win32-macho.c`
Same as previous, but for `x86_64-pc-win32-macho`. Role is unusual-object-format target acceptance coverage. Risk/study: primarily driver configuration validation.

## `sources/llvm-project/clang/test/Misc/working-directory.c`
Tests `-working-directory` by including `working-directory.h` from `%S` while compiling `working-directory.c` by basename. Symbol `Foo bar;` just forces header use. Risk/study: path resolution rather than semantics.

## `sources/llvm-project/clang/test/Misc/wrong-encoding.c`
Asserts-enabled regression for diagnostics over malformed source encoding and odd byte sequences in comments/literals. No runtime logic. Risk/study: crash-resistance and escaped rendering are the important behaviors.

## `sources/llvm-project/clang/test/Misc/wrong-encoding2.c`
Another malformed-encoding no-crash test with `-fmessage-length=100`. Single long garbage string literal is enough to exercise diagnostic formatting. Risk/study: absence of assertion failures is the contract.

## `sources/llvm-project/clang/test/Modules/ASTSignature.c`
Modules/PCH binary test comparing two `MyHeader2.pcm` files built under different contexts to ensure identical AST block hash but different file signature. Symbols `my_int`, `var`; depends on `llvm-bcanalyzer`. Risk/study: guards relocatability and signature-hash coverage.

## `sources/llvm-project/clang/test/Modules/ComplexExplicitSpecifier.cpp`
C++20 modules test for `explicit(bool)` constructor templates across module interface/import/object-emission steps. Key symbol is `Foo<T>::Foo(Args&&...)` with `explicit(sizeof...(Args)==1)`. Risk/study: ensures explicit-specifier semantics survive PCM serialization.

## `sources/llvm-project/clang/test/Modules/DebugInfo-fmodule-name.c`
Debug-info test ensuring `-fmodule-name=MainA` with object-format modules emits imported `DIModule` metadata without creating skeleton compile units/dwo IDs. Depends on framework header `MainA/MainPriv.h`. Risk/study: DWARF metadata shape, not C semantics.

## `sources/llvm-project/clang/test/Modules/DebugInfoNamespace.cpp`
Checks module-scoped namespace/type debug info: imported `N::B` should appear under module `B` and namespace `N`. Symbols `using namespace N; B b;`. Risk/study: debug-scope ownership after module import is the focus.

## `sources/llvm-project/clang/test/Modules/DebugInfoSubmoduleImport.c`
Validates debug metadata for multiple imported submodules, with and without local submodule visibility. Includes `DebugSubmoduleA.h/B.h`; expected `DIModule` nesting and split-DWARF metadata are key. Risk/study: AIX excluded; LLDB-tuned metadata may be fragile.

## `sources/llvm-project/clang/test/Modules/DebugInfoSubmodules.c`
Debug-info regression for submodule scopes when importing `DebugSubmoduleA.h`, which brings `B` transitively. Symbols `struct A/B` live in separate `DIModule`s. Risk/study: uses `-debug-only=pchcontainer`, so assert-enabled/internal logging paths matter.

## `sources/llvm-project/clang/test/Modules/ExtDebugInfo.cpp`
Large debug-info integration test comparing modules and PCH behavior for forward declarations, explicit instantiations, local definitions, anonymous enums/namespaces, and imported entities. Important symbols come from `DebugCXX` plus local `PureFwdDecl`, `Specialized<int>::Member`, etc. Risk/study: extremely broad metadata golden; line numbers and DI flags are brittle.

## `sources/llvm-project/clang/test/Modules/GH109879-1.cpp`
Regression for module import visibility of `extern "C" void foo(struct Bar)` when only declared in module `A` and re-exported through `B` without a visible matching `Bar`. `C.cpp` should reject call because declaration is not visible. Risk/study: named-modules visibility, not linkage, is under test.

## `sources/llvm-project/clang/test/Modules/GH109879-2.cpp`
Counterpart to prior regression: `foo.h` supplies both `Bar` and `foo`, `A` re-exports `::foo`, and user includes header plus imports `B`; call should succeed. Key config is global module fragment include plus `using ::foo`. Risk/study: demonstrates the needed pattern to make C declarations visible across modules.

## `sources/llvm-project/clang/test/Modules/GH153933.cpp`
Regression for importing a module that includes a header defining a virtual-returning template instance `B<void> x`, while the same header is also included textually later. Role is AST/module merge stability. Risk/study: no diagnostics expected; likely catches duplicate-definition or deserialization issues.

## `sources/llvm-project/clang/test/Modules/GH154840.cpp`
Complex legacy-modules dependency graph stress test around `std::vec`, nested member types, recursive initialization, and multiple PCM import orders. Key symbols are `project::thing`, `other::data`, and assignment in `func`. Risk/study: merge/deserialization order across multiple PCMs is the bug surface.

## `sources/llvm-project/clang/test/Modules/GH155028-1.cpp`
Tests `__underlying_type` inside separately built submodules that each declare their own `enum E1 {}`. `M.B` computes `using T = __underlying_type(E1);`. Risk/study: ensures submodule-local enum lookup does not cross-contaminate identical names.

## `sources/llvm-project/clang/test/Modules/GH170084.cpp`
Legacy-modules graph regression for template member calls on `absl::set`, incomplete `pair`, and multiple dependent headers/modules. Important symbols are `absl::set::iterator`, `contains`, and `pair<iterator>`. Risk/study: verifies lookup/instantiation survive modular import layering.

## `sources/llvm-project/clang/test/Modules/GH170429.cpp`
System-module diagnostic hermeticity test: deprecation and `-Wdelete-non-virtual-dtor` should still surface from templates instantiated in user code, while unrelated system-header warnings stay suppressed. Key symbols `make_unique`, `delete_ptr`, `C`, `Base/Derived`. Risk/study: serialized PCM diagnostic state must not leak caller flags incorrectly.

## `sources/llvm-project/clang/test/Modules/GH60336-2.cpp`
In-source module-build regression for concept subsumption across submodules `std`, `std.concepts`, `std.functional`. Important concepts `same_as`, `common_reference_with`, `sentinel_for`; static_assert checks overload resolution. Risk/study: concept visibility/import sequencing is the core.

## `sources/llvm-project/clang/test/Modules/GH60336.cpp`
Similar concept-subsumption test but with nested system submodules and more realistic `std` layering. Important concepts `assignable_from`, `sentinel_for`, `nothrow_sentinel_for`; function overloads verify subsumption. Risk/study: stresses module import plus constrained-function ordering.

## `sources/llvm-project/clang/test/Modules/GH77953.cpp`
C++20 modules regression for friend `operator==` in a constrained variadic template and later explicit instantiation in an importer. Key symbols `concept c`, `struct a`, friend `operator==`. Risk/study: checks friend injection/instantiation across PCM boundaries.

## `sources/llvm-project/clang/test/Modules/Inputs/ASTHash/my_header_1.h`
Defines `typedef int my_int;`, the base type for AST-hash tests. Minimal dependency footprint. Risk/study: changing this alters both AST block and signature expectations upstream.

## `sources/llvm-project/clang/test/Modules/Inputs/ASTHash/my_header_2.h`
Includes `my_header_1.h` and declares `extern my_int var;`; used to build reproducible module ASTs. Role is small but cross-file dependent. Risk/study: declaration/definition split is intentional for hashing tests.

## `sources/llvm-project/clang/test/Modules/Inputs/AddRemovePrivate.framework/Headers/AddRemovePrivate.h`
Empty public framework header fixture. No symbols/config; used only for module-map/private-header add/remove scenarios. Risk/study: path presence matters more than content.

## `sources/llvm-project/clang/test/Modules/Inputs/AlsoDependsOnModule.framework/Headers/AlsoDependsOnModule.h`
Framework header that `#import`s `<Module/Module.h>` and expects a “treating #import as module import” warning. Role is dependency-edge and diagnostic fixture. Risk/study: content is tiny but module resolution must succeed.

## `sources/llvm-project/clang/test/Modules/Inputs/CmdLine.framework/Headers/CmdLine.h`
Header whose API changes under `FOO_RETURNS_INT_PTR`; `foo` returns `int*` or `float*`. Role is module-cache invalidation/config-macro sensitivity fixture. Risk/study: macro-controlled signature drift is intentional.

## `sources/llvm-project/clang/test/Modules/Inputs/Conflicts/conflict_a.h`
Defines global `int conflict_a;`; used as a simple conflicting declaration/definition payload. Risk/study: global definition, not declaration, matters for ODR/module conflict tests.

## `sources/llvm-project/clang/test/Modules/Inputs/Conflicts/conflict_b.h`
Defines global `int conflict_b;`; companion to `conflict_a.h`. Same role/risk: intentional owning definition.

## `sources/llvm-project/clang/test/Modules/Inputs/DebugCXX.h`
Rich C++ debug-info fixture defining records, enums, templates, explicit instantiations, anonymous types, inheritance, and forward declarations inside/outside `DebugCXX`. Important symbols include `Struct`, `Enum`, `Template`, `Outer::Inner`, `Virtual`, `Template1`, `Specialized`, `WithSpecializedBase`. Risk/study: this header is the semantic backbone for several debug metadata tests.

## `sources/llvm-project/clang/test/Modules/Inputs/DebugDwoId.h`
Tiny guard-wrapped `struct Dummy {};` header for DWO-ID/debug-split tests. No dependencies beyond include guard. Risk/study: stable placeholder type.

## `sources/llvm-project/clang/test/Modules/Inputs/DebugInfoNamespace/A.h`
Declares `namespace N { struct A {}; }`; simple namespace/type fixture. Used to create module-scoped namespace metadata. Risk/study: minimal by design.

## `sources/llvm-project/clang/test/Modules/Inputs/DebugInfoNamespace/B.h`
Declares `namespace N { struct B {}; }`; counterpart to `A.h` for cross-module namespace debug info. Risk/study: ownership of `N` in debug metadata is what matters.

## `sources/llvm-project/clang/test/Modules/Inputs/DebugNestedA.h`
Template/inheritance fixture with `Base`, `A`, and typedef `AF`; used for nested debug info / template emission cases. Risk/study: inline definitions trigger instantiated debug types.

## `sources/llvm-project/clang/test/Modules/Inputs/DebugNestedB.h`
Includes `DebugNestedA.h` and defines `C::run(AF&)` calling `af.f()`. Role is to reference typedef-instantiated template members across headers. Risk/study: ensures nested debug type/member resolution.

## `sources/llvm-project/clang/test/Modules/Inputs/DebugObjC.h`
Large Objective-C debug-info fixture: classes, category, protocol with inner enum, forward/defined structs, typedef’d anonymous record types, and globals. Important symbols `ObjCClass`, `ObjCProtocol`, `TypedefUnion/Enum/Struct`, `GlobalUnion/Struct/Enum`. Risk/study: mixed ObjC/C debug metadata coverage.

## `sources/llvm-project/clang/test/Modules/Inputs/DebugObjCImport.h`
`@import Empty; struct DebugObjCImport {};` minimal imported-module debug fixture. Role is ensuring imported ObjC modules do not break C struct metadata. Risk/study: almost all behavior is in the import side.

## `sources/llvm-project/clang/test/Modules/Inputs/DebugSubmoduleA.h`
Defines `struct A { int a; };` for submodule debug tests. Risk/study: scope/module ownership matters, not structure complexity.

## `sources/llvm-project/clang/test/Modules/Inputs/DebugSubmoduleB.h`
Defines `struct B { int b; };`; paired with previous for multi-submodule debug metadata. Risk/study: same.

## `sources/llvm-project/clang/test/Modules/Inputs/DependsOnModule.framework/Frameworks/SubFramework.framework/Headers/Other.h`
Declares `double *sub_framework_other;`; public subframework leaf header. Role is module/subframework inclusion payload. Risk/study: global definition intentionally simple.

## `sources/llvm-project/clang/test/Modules/Inputs/DependsOnModule.framework/Frameworks/SubFramework.framework/Headers/SubFramework.h`
Includes `SubFramework/Other.h` and defines `float *sub_framework;`; models umbrella-to-leaf subframework exposure. Risk/study: public include chain is the important part.

## `sources/llvm-project/clang/test/Modules/Inputs/DependsOnModule.framework/Headers/DependsOnModule.h`
Includes `<Module/Module.h>`, defines macro `DEPENDS_ON_MODULE`, marks it private, and expects import-as-module warning. Role is module dependency plus private-macro propagation coverage. Risk/study: header content is partly diagnostic fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/DependsOnModule.framework/Headers/coroutines.h`
Feature gate asserting `__cpp_impl_coroutine` is enabled. Role is config-sensitive header used to test per-module language-feature requirements. Risk/study: failure indicates wrong compile mode, not header bug.

## `sources/llvm-project/clang/test/Modules/Inputs/DependsOnModule.framework/Headers/cxx_other.h`
Defines class `CXXOnly` with ctor/dtor declarations; used to test language-mode-specific submodules. Risk/study: intentionally invalid for C mode if included incorrectly.

## `sources/llvm-project/clang/test/Modules/Inputs/DependsOnModule.framework/Headers/not_coroutines.h`
Inverse of `coroutines.h`: errors if coroutine feature is enabled. Role is negative feature gating. Risk/study: configuration-specific.

## `sources/llvm-project/clang/test/Modules/Inputs/DependsOnModule.framework/Headers/not_cxx.h`
Declares `extern int template;`, intentionally awkward in C++. Role is ensuring non-C++ header constraints are respected. Risk/study: keyword collision is deliberate.

## `sources/llvm-project/clang/test/Modules/Inputs/DependsOnModule.framework/Headers/not_objc.h`
Declares `int NSObject;`, intentionally colliding with ObjC naming conventions. Role is non-ObjC mode fixture. Risk/study: inclusion in ObjC contexts would be problematic by design.

## `sources/llvm-project/clang/test/Modules/Inputs/DependsOnModule.framework/Headers/other.h`
Defines `int depends_on_module_other;`; simple extra public header for module membership tests. Risk/study: global definition.

## `sources/llvm-project/clang/test/Modules/Inputs/DependsOnModule.framework/PrivateHeaders/DependsOnModulePrivate.h`
Defines `int depends_on_module_private;`; private-header visibility fixture. Risk/study: private/public partitioning, not logic, is important.

## `sources/llvm-project/clang/test/Modules/Inputs/DiagOutOfDate.h`
Defines `const int a = 1;`; tiny header for out-of-date diagnostic/module rebuild tests. Risk/study: edits affect cache invalidation baselines.

## `sources/llvm-project/clang/test/Modules/Inputs/ExtensionTestA.h`
Declares `extern int ExtensionA;`; simple extension/module-import payload. Risk/study: none beyond symbol presence.

## `sources/llvm-project/clang/test/Modules/Inputs/F.framework/Headers/F.h`
Empty framework umbrella header. Role is path/module existence only. Risk/study: content intentionally absent.

## `sources/llvm-project/clang/test/Modules/Inputs/F.framework/PrivateHeaders/NS.h`
Private ObjC/C++-style API fixture: `struct NS`, enum `NSE`, `NS_ENUM` macro, and typedef’d `NSMyEnum`. Role is private-header import and enum spelling coverage. Risk/study: macro-generated enum syntax is intentional.

## `sources/llvm-project/clang/test/Modules/Inputs/FooFramework.framework/PrivateHeaders/Bar.h`
Declares Objective-C `@interface Bar`. Role is private framework symbol visibility fixture. Risk/study: minimal.

## `sources/llvm-project/clang/test/Modules/Inputs/FooFramework.framework/PrivateHeaders/Baz_Private.h`
Guarded empty private header. Role is umbrella/private-header discovery fixture. Risk/study: filename and guard are the point.

## `sources/llvm-project/clang/test/Modules/Inputs/FooFramework.framework/PrivateHeaders/Foo.h`
Defines root `NSObject` and subclass `Foo`; used for private ObjC framework/module tests. Important symbols are alloc/init/retain/release declarations. Risk/study: simplified ObjC runtime model is deliberate.

## `sources/llvm-project/clang/test/Modules/Inputs/FooFramework.framework/PrivateHeaders/FooUmbrella.h`
Umbrella-style private header importing `Foo.h` and `Bar.h`. Role is private umbrella aggregation. Risk/study: ordering may matter for some module map tests.

## `sources/llvm-project/clang/test/Modules/Inputs/GNUAsm/NeedsGNUInlineAsm.framework/Headers/NeedsGNUInlineAsm.h`
Empty umbrella/header for GNU inline asm requirement tests. Role is just framework presence. Risk/study: actual behavior lives in sibling `asm.h`.

## `sources/llvm-project/clang/test/Modules/Inputs/GNUAsm/NeedsGNUInlineAsm.framework/Headers/asm.h`
Contains `__asm("foo");`; fixture to require GNU inline asm parsing. Risk/study: inclusion in wrong language mode should surface desired diagnostics.

## `sources/llvm-project/clang/test/Modules/Inputs/HasSubModules.framework/Frameworks/Sub.framework/Headers/Sub.h`
Includes `<Sub/Types.h>`; subframework umbrella header. Role is public submodule aggregation. Risk/study: path-based module resolution.

## `sources/llvm-project/clang/test/Modules/Inputs/HasSubModules.framework/Frameworks/Sub.framework/Headers/Types.h`
Defines `FrameworkSubStruct` with `name/version`; payload for subframework module contents. Risk/study: stable ABI-like struct for lookup tests.

## `sources/llvm-project/clang/test/Modules/Inputs/HasSubModules.framework/Frameworks/Sub.framework/PrivateHeaders/SubPriv.h`
Includes public `Types.h` and adds distinguishing comment. Role is private subframework header differing only textually from public header. Risk/study: non-identical content avoids accidental header deduplication.

## `sources/llvm-project/clang/test/Modules/Inputs/HasSubModules.framework/Headers/HasSubModules.h`
Imports `<Sub/Sub.h>`; top-level framework exposing subframework API. Role is cross-framework umbrella dependency. Risk/study: relies on subframework module correctness.

## `sources/llvm-project/clang/test/Modules/Inputs/HasSubModules.framework/PrivateHeaders/HasSubModulesPriv.h`
Imports `<Sub/SubPriv.h>`; private counterpart to public umbrella. Role is private subframework reachability. Risk/study: mostly path/module-map behavior.

## `sources/llvm-project/clang/test/Modules/Inputs/ImportNameInDir.h`
Imports `<NameInDir/NameInDir.h>` then `#undef NAME_IN_DIR`; fixture for import-by-framework-name and macro cleanup. Risk/study: verifies import doesn’t crash and macro is visible.

## `sources/llvm-project/clang/test/Modules/Inputs/MacroFabs1.h`
Redefines `fabs` and `my_fabs` as identity macros. Role is macro import/redefinition fixture. Risk/study: intentionally stomps common names.

## `sources/llvm-project/clang/test/Modules/Inputs/Main.framework/Frameworks/Sub.framework/Headers/B.h`
Empty `B.h` under subframework. Role is include-path presence only. Risk/study: none.

## `sources/llvm-project/clang/test/Modules/Inputs/Main.framework/Frameworks/Sub.framework/Headers/Sub.h`
Subframework umbrella importing `"B.h"`. Role is nested framework include path. Risk/study: relative include semantics.

## `sources/llvm-project/clang/test/Modules/Inputs/Main.framework/Frameworks/Sub.framework/PrivateHeaders/BPriv.h`
Empty private subframework leaf. Role is private-header discovery fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/Main.framework/Frameworks/Sub.framework/PrivateHeaders/SubPriv.h`
Private umbrella importing `"BPriv.h"`. Role is private nested framework aggregation.

## `sources/llvm-project/clang/test/Modules/Inputs/Main.framework/Headers/A.h`
Empty public leaf header. Role is umbrella composition placeholder.

## `sources/llvm-project/clang/test/Modules/Inputs/Main.framework/Headers/Main.h`
Public umbrella importing `"A.h"`. Role is top-level framework include graph root.

## `sources/llvm-project/clang/test/Modules/Inputs/Main.framework/PrivateHeaders/APriv.h`
Empty private leaf header. Role is private umbrella composition placeholder.

## `sources/llvm-project/clang/test/Modules/Inputs/Main.framework/PrivateHeaders/MainPriv.h`
Private umbrella importing `"APriv.h"`. Role is private framework entry point.

## `sources/llvm-project/clang/test/Modules/Inputs/MainA.framework/Frameworks/Sub.framework/Headers/B.h`
Empty like `Main.framework` variant; used where framework name differences matter. Risk/study: path identity only.

## `sources/llvm-project/clang/test/Modules/Inputs/MainA.framework/Frameworks/Sub.framework/Headers/Sub.h`
Imports `"B.h"`; subframework umbrella for `MainA`. Role mirrors `Main`.

## `sources/llvm-project/clang/test/Modules/Inputs/MainA.framework/Frameworks/Sub.framework/PrivateHeaders/BPriv.h`
Empty private leaf fixture for `MainA` subframework.

## `sources/llvm-project/clang/test/Modules/Inputs/MainA.framework/Frameworks/Sub.framework/PrivateHeaders/SubPriv.h`
Private umbrella importing `"BPriv.h"` for `MainA`. Role is path/module-name-sensitive fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/MainA.framework/Headers/A.h`
Empty public leaf for `MainA`. No symbols.

## `sources/llvm-project/clang/test/Modules/Inputs/MainA.framework/Headers/Main.h`
Public umbrella importing `"A.h"`; used by module-name/debug-info tests.

## `sources/llvm-project/clang/test/Modules/Inputs/MainA.framework/PrivateHeaders/APriv.h`
Empty private leaf for `MainA`. No symbols.

## `sources/llvm-project/clang/test/Modules/Inputs/MainA.framework/PrivateHeaders/MainPriv.h`
Private umbrella importing `"APriv.h"`; used by `DebugInfo-fmodule-name.c`.

## `sources/llvm-project/clang/test/Modules/Inputs/MethodPoolA.h`
Objective-C method-pool fixture defining interfaces `A`, `B : A`, `C` with differing selectors. Role is selector lookup/merging across modules. Risk/study: declaration shape intentionally collides with other method-pool headers.

## `sources/llvm-project/clang/test/Modules/Inputs/MethodPoolASub.h`
Category on `A` plus protocol `P3`; adds methods `method3/4/5` and protocol properties. Role is category/protocol method-pool augmentation. Risk/study: cross-header selector conflicts are intentional.

## `sources/llvm-project/clang/test/Modules/Inputs/MethodPoolASub2.h`
Second category on `A` redeclaring `method4`; fixture for duplicate selector merging. Risk/study: conflict is expected test input.

## `sources/llvm-project/clang/test/Modules/Inputs/MethodPoolB.h`
Defines interface `B` with selectors overlapping `A`’s but different signatures. Role is ambiguous method-pool lookup. Risk/study: spacing/emptiness irrelevant; signature conflict is the point.

## `sources/llvm-project/clang/test/Modules/Inputs/MethodPoolBSub.h`
Category on `B` adding `method3/4/6`; used to grow selector pool with alternative return types. Risk/study: `method6` collides with unrelated class below.

## `sources/llvm-project/clang/test/Modules/Inputs/MethodPoolBSub2.h`
Defines unrelated interface `TotallyUnrelated` with `method6`; tests selector lookup not tied to inheritance. Risk/study: deliberate ambiguity.

## `sources/llvm-project/clang/test/Modules/Inputs/MethodPoolCombined1.h`
Imports `MethodPoolString1` and declares `A -stringValue`; role is combined-method-pool fixture with imported selectors. Risk/study: `stringValue` overlap is the interesting bit.

## `sources/llvm-project/clang/test/Modules/Inputs/MethodPoolCombined2.h`
Imports `MethodPoolString2`; companion to previous. No local symbols.

## `sources/llvm-project/clang/test/Modules/Inputs/MethodPoolString1.h`
Defines `S1 -stringValue`; selector pool source. Minimal risk.

## `sources/llvm-project/clang/test/Modules/Inputs/MethodPoolString2.h`
Defines `S2 -stringValue`; second selector source. Used for ambiguity/merging.

## `sources/llvm-project/clang/test/Modules/Inputs/Modified/A.h`
Declares `int getA();`; small header for modified-header/module invalidation tests. Risk/study: signature stability baseline.

## `sources/llvm-project/clang/test/Modules/Inputs/Modified/B.h`
`@import ModA; int getB();`; tests import plus textual declaration after module updates. Risk/study: dependency edge to `ModA` is key.

## `sources/llvm-project/clang/test/Modules/Inputs/Module.framework/Frameworks/SubFramework.framework/Headers/SubFramework.h`
Guarded subframework header defining private macro marker and `char *module_subframework;`. Role is subframework import plus macro-privacy fixture. Risk/study: global definition and `#__private_macro` are intentional.

## `sources/llvm-project/clang/test/Modules/Inputs/Module.framework/Headers/Buried/Treasure.h`
Declares `unsigned *Buried_Treasure;`; nested-header path fixture under public framework tree. Risk/study: buried path discovery.

## `sources/llvm-project/clang/test/Modules/Inputs/Module.framework/Headers/Module.h`
Core framework umbrella for many module tests: ObjC `Module`, macros, nested includes, asm statement, typedef `FILE`, and macro undef behavior. Important symbols `getModuleVersion`, `Module_Sub`, `myFile`, `MODULE_H_MACRO`. Risk/study: this header mixes language features deliberately to exercise module serialization/import.

## `sources/llvm-project/clang/test/Modules/Inputs/Module.framework/Headers/NotInModule.h`
Declares `int not_in_module;`; used when a header exists on disk but should be outside module membership. Risk/study: inclusion policy, not API, matters.

## `sources/llvm-project/clang/test/Modules/Inputs/Module.framework/Headers/Sub.h`
Includes `<Module/Sub2.h>` and defines `int *Module_Sub;`; public subheader for umbrella. Risk/study: nested include chain.

## `sources/llvm-project/clang/test/Modules/Inputs/Module.framework/Headers/Sub2.h`
Defines `int *Module_Sub2;`; leaf public header. Risk/study: global definition.

## `sources/llvm-project/clang/test/Modules/Inputs/Module.framework/PrivateHeaders/ModulePrivate.h`
Defines `int module_private;`; private-header visibility fixture. No extra deps.

## `sources/llvm-project/clang/test/Modules/Inputs/ModuleDiags/has_errors.h`
Defines `static void foo(void) { }` twice to force a redefinition error during module build/use. Role is error-propagation fixture. Risk/study: intentional brokenness.

## `sources/llvm-project/clang/test/Modules/Inputs/ModuleDiags/has_warnings.h`
Defines `int int_val; float *float_ptr = &int_val;` to force incompatible-pointer warning. Role is warning-propagation fixture. Risk/study: intentionally invalid initialization.

## `sources/llvm-project/clang/test/Modules/Inputs/ModuleMapLocations/Both/a.h`
Empty header under module-map location tests. Role is path placeholder.

## `sources/llvm-project/clang/test/Modules/Inputs/ModuleMapLocations/Both/b.h`
Declares `void wont_be_found1(void);`; used to distinguish which module map/header discovery path won. Risk/study: symbol name documents expected failure to find.

## `sources/llvm-project/clang/test/Modules/Inputs/ModuleMapLocations/Both/module.map`
Defines module `both` using header `"b.h"`. Role is explicit module-map location precedence fixture. Risk/study: relative path resolution only.

## `sources/llvm-project/clang/test/Modules/Inputs/ModuleMapLocations/Both_F.framework/Headers/a.h`
Imports `Module` and declares `will_be_found2`; framework header for location-precedence tests. Risk/study: prevents redefinition and signals chosen source.

## `sources/llvm-project/clang/test/Modules/Inputs/ModuleMapLocations/Both_F.framework/Headers/b.h`
Declares `void wont_be_found2(void);`; alternative header not expected to win. Role mirrors non-framework case.

## `sources/llvm-project/clang/test/Modules/Inputs/ModuleMapLocations/Both_F.framework/module.map`
Defines `framework module Both_F { header "b.h" }`; explicit framework module-map precedence fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/ModuleMapLocations/Inferred.framework/Headers/Inferred.h`
Empty inferred-framework header. Role is fallback/inferred module presence only.

## `sources/llvm-project/clang/test/Modules/Inputs/ModuleMapLocations/Module_Map/a.h`
Declares `void will_be_found1(void);`; expected-winning header under `module.map` location tests. Risk/study: name documents intent.

## `sources/llvm-project/clang/test/Modules/Inputs/ModuleMapLocations/Module_Map/module.map`
Defines module `module_map` with header `"a.h"`. Role is direct module-map discovery fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/ModuleMapLocations/Module_Map/module_private.map`
Defines submodule `module_map.Private` with `private.h`; tests private-module-map discovery. Risk/study: explicit private-module parsing.

## `sources/llvm-project/clang/test/Modules/Inputs/ModuleMapLocations/Module_Map/private.h`
Empty private header for previous private map. No symbols.

## `sources/llvm-project/clang/test/Modules/Inputs/ModuleMapLocations/Module_Map_F.framework/Headers/a.h`
Empty framework public header. Used only for framework module-map location.

## `sources/llvm-project/clang/test/Modules/Inputs/ModuleMapLocations/Module_Map_F.framework/PrivateHeaders/private.h`
Empty private framework header. Role is private module-map discovery.

## `sources/llvm-project/clang/test/Modules/Inputs/ModuleMapLocations/Module_Map_F.framework/module.map`
Defines `framework module Module_Map_F { header "a.h" }`; framework map-location fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/ModuleMapLocations/Module_Map_F.framework/module_private.map`
Defines explicit framework submodule `Module_Map_F.Private` over `private.h`. Role is private framework map discovery.

## `sources/llvm-project/clang/test/Modules/Inputs/ModuleMapLocations/Module_ModuleMap/a.h`
Declares `void will_be_found1(void);`; another module-map naming variant fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/ModuleMapLocations/Module_ModuleMap_F.framework/Headers/a.h`
Empty framework header for `module.modulemap` naming tests.

## `sources/llvm-project/clang/test/Modules/Inputs/ModuleMapLocations/Module_ModuleMap_F.framework/PrivateHeaders/private.h`
Empty private header used with alternate framework module-map filename tests.

## `sources/llvm-project/clang/test/Modules/Inputs/MutuallyRecursive1.framework/Headers/MutuallyRecursive1.h`
Imports `MutuallyRecursive2`; one half of mutual framework import cycle. Role is cycle handling test. Risk/study: no guards on purpose.

## `sources/llvm-project/clang/test/Modules/Inputs/MutuallyRecursive2.framework/Headers/MutuallyRecursive2.h`
Imports `MutuallyRecursive1`; completes mutual cycle. Same role/risk.

## `sources/llvm-project/clang/test/Modules/Inputs/NameInDir.framework/Headers/NameInDir.h`
Defines `NAME_IN_DIR 1`; framework-name import fixture. Risk/study: macro visibility after import.

## `sources/llvm-project/clang/test/Modules/Inputs/NameInDir2.framework/Headers/NameInDir2.h`
Empty second framework-name fixture. No symbols.

## `sources/llvm-project/clang/test/Modules/Inputs/NameInDirInferred.framework/Headers/NameInDirInferred.h`
Empty inferred-name framework header. Role is inferred-module discovery.

## `sources/llvm-project/clang/test/Modules/Inputs/NoUmbrella.framework/Headers/A.h`
Defines `no_umbrella_A` and an inline `has_warning` missing return path. Role is no-umbrella/system-module warning-suppression fixture. Risk/study: warning is intentionally suppressible.

## `sources/llvm-project/clang/test/Modules/Inputs/NoUmbrella.framework/Headers/B.h`
Defines `int no_umbrella_B;`; simple sibling header for umbrella-less framework tests.

## `sources/llvm-project/clang/test/Modules/Inputs/NoUmbrella.framework/Headers/Boom.h`
Contains gibberish text to force parse failure if this non-umbrella header is pulled in. Role is exclusion/umbrella coverage. Risk/study: intentionally invalid.

## `sources/llvm-project/clang/test/Modules/Inputs/NoUmbrella.framework/Headers/SubDir/C.h`
Defines `int no_umbrella_C;`; subdirectory header for umbrella-less discovery tests.

## `sources/llvm-project/clang/test/Modules/Inputs/NoUmbrella.framework/PrivateHeaders/A_Private.h`
Defines `int no_umbrella_A_private;`; private-header counterpart. Role is private visibility.

## `sources/llvm-project/clang/test/Modules/Inputs/NoUmbrella.framework/PrivateHeaders/B_Private.h`
Defines `int no_umbrella_B_private;`; same role as prior.

## `sources/llvm-project/clang/test/Modules/Inputs/NotAModule.framework/Headers/NotAModule.h`
Declares `extern int not_a_module;`; framework header used when directory looks like framework but lacks module setup. Risk/study: external declaration avoids ODR noise.

## `sources/llvm-project/clang/test/Modules/Inputs/PR137102/type_aware_destroying_new_delete.h`
Fixture for type-aware/destroying new-delete lookup across members, templates, and global operators. Important symbols `A`..`E`, `std::destroying_delete_t`, `std::type_identity`, and `in_module_tests`. Risk/study: operator lookup correctness, not runtime behavior, is the target.

## `sources/llvm-project/clang/test/Modules/Inputs/PR20399/FirstHeader.h`
Header-chain regression with `SecondHeader.h`, `stl_map.h`, and `vector`; typedef `std::map<int>::iterator el` and `func()` calling `std::vector<int>::func()`. Role is lazy deserialization chain fixture. Risk/study: unusual STL stubs are deliberate.

## `sources/llvm-project/clang/test/Modules/Inputs/PR20399/SecondHeader.h`
Defines template `Address` and specialization on `std::vector<bool>` via iterator inheritance. Role is part of the lazy deserialization chain. Risk/study: dependent type resolution is the stress point.

## `sources/llvm-project/clang/test/Modules/Inputs/PR20399/stl_map.h`
Mini-STL stub with `reverse_iterator`, `operator-`, and `map::iterator`; used by PR20399 fixtures. Risk/study: intentionally incomplete standard-library facsimile.

## `sources/llvm-project/clang/test/Modules/Inputs/PR20786/TBranchProxy.h`
Includes `random.h` and `TFormula.h`; top of an include cycle/reuse regression chain. No local symbols. Risk/study: the include graph is the point.

## `sources/llvm-project/clang/test/Modules/Inputs/PR20786/TFormula.h`
Includes `TMath.h`; middle of same cycle. Minimal by design.

## `sources/llvm-project/clang/test/Modules/Inputs/PR20786/TMath.h`
Includes `random.h`; closes cycle path used in module deserialization tests.

## `sources/llvm-project/clang/test/Modules/Inputs/PR20786/random.h`
Defines `std::mersenne_twister_engine` friend `operator==` and `random_device` containing the engine. Role is requiring a complete type through recursive include chains. Risk/study: friend injection and completeness are the bug surface.

## `sources/llvm-project/clang/test/Modules/Inputs/PR21547/FirstHeader.h`
Template matrix fixture: `TMatrixT`, typedef `TMatrixD`, conversion ctor, destructor, `Determinant` calling `f(*this)`, and explicit instantiations for `float/double`. Role is template instantiation/ODR merge regression. Risk/study: out-of-class use through typedef is important.

## `sources/llvm-project/clang/test/Modules/Inputs/PR21687/a.h`
Declares polymorphic `struct X { X(); virtual ~X(); };`; baseline for ctor/dtor/new tests. Risk/study: complete type with virtual dtor triggers codegen paths.

## `sources/llvm-project/clang/test/Modules/Inputs/PR21687/b.h`
Includes `a.h` and defines `X *n = new X;`; forces dynamic allocation at namespace scope. Role is codegen/serialization regression. Risk/study: global side effect is intentional.

## `sources/llvm-project/clang/test/Modules/Inputs/PR21687/c.h`
Includes `a.h`, defines inline copy construction `f()`, then includes `b.h` and creates globals `x, y(x)`. Role is combined copy/new/global-init stress. Risk/study: multiple construction forms exercise deserialization order.

## `sources/llvm-project/clang/test/Modules/Inputs/PR24954/A.h`
Includes `B.h` and defines template `Expr::print` streaming `B::setw(42)` and `B::endl` to `basic_ostream`. Role is operator lookup/friend resolution regression. Risk/study: dependent `operator<<` overload set is the focus.

## `sources/llvm-project/clang/test/Modules/Inputs/PR24954/B.h`
Minimal iostream-like namespace `B` with `basic_ostream`, manipulator `endl`, friend operator declarations, `setw`, and template `S2`. Role is the overload set consumed by `Expr`. Risk/study: friend injection and dependent lookup.

## `sources/llvm-project/clang/test/Modules/Inputs/PR25501/Vector.h`
Defines `_Vector_base` and `vector` with default ctor and converting ctor. Role is duplicate header/module merge fixture. Risk/study: simple type used to detect duplicated definitions.

## `sources/llvm-project/clang/test/Modules/Inputs/PR25501/a0.h`
Includes `Vector.h`; leaf include node for duplication tests.

## `sources/llvm-project/clang/test/Modules/Inputs/PR25501/a1.h`
Also includes `Vector.h`; sibling include node.

## `sources/llvm-project/clang/test/Modules/Inputs/PR25501/a2.h`
Includes `a0.h`, defines global `vector aaa = vector();`, then includes `a1.h`. Role is repeated definition/merge-order stress. Risk/study: global definition plus duplicated includes is intentional.

## `sources/llvm-project/clang/test/Modules/Inputs/PR25501/b.h`
Includes `Vector.h` and defines same global `vector aaa = vector();`; counterpart for conflict/merge tests.

## `sources/llvm-project/clang/test/Modules/Inputs/PR26014/A.h`
Defines `underlying_type` if guard absent, then includes `B.h`; module merge fixture around repeated builtin-trait wrappers. Risk/study: duplicate guarded template definitions across headers.

## `sources/llvm-project/clang/test/Modules/Inputs/PR26014/B.h`
Same guarded `underlying_type` definition as `A.h`. Role is duplicate canonical template through separate headers. Risk/study: include guards should prevent redeclaration issues when merged.

## `sources/llvm-project/clang/test/Modules/Inputs/PR26179/A.h`
Includes `basic_string.h` and `B.h`; top of static-data-member definition merge regression. No local symbols. Risk/study: repeated inclusion of same primary template.

## `sources/llvm-project/clang/test/Modules/Inputs/PR26179/B.h`
Includes `basic_string.h`; sibling of `A.h` in same regression.

## `sources/llvm-project/clang/test/Modules/Inputs/PR26179/basic_string.h`
Guarded `basic_string<T>` with static member `_S_empty_rep_storage` and out-of-class definition. Role is duplicate static-data-member merge fixture. Risk/study: definition emission/merging.

## `sources/llvm-project/clang/test/Modules/Inputs/PR27041/Rtypes.h`
Empty header in PR27041 chain. Role is placeholder only.

## `sources/llvm-project/clang/test/Modules/Inputs/PR27041/TGenericClassInfo.h`
Opens `namespace std` twice with `float_round_style`, then includes `TSchemaHelper.h`. Role is namespace reopening / duplicate enum regression. Risk/study: identical enum definitions across headers.

## `sources/llvm-project/clang/test/Modules/Inputs/PR27041/TSchemaHelper.h`
Defines same `std::float_round_style` enum. Companion for duplicate std-namespace reopening test.

## `sources/llvm-project/clang/test/Modules/Inputs/PR27186/Rtypes.h`
Includes `<stddef.h>` and typedefs `struct timespec` to `timespec_t`; used with stub stddef/time headers. Risk/study: incomplete-type typedef through system-header layering.

## `sources/llvm-project/clang/test/Modules/Inputs/PR27186/stddef.h`
Empty stub `stddef.h` for previous regression. Role is include interception only.

## `sources/llvm-project/clang/test/Modules/Inputs/PR27186/time.h`
Declares `struct timespec;`; completion source for `timespec_t` regression. Risk/study: incomplete declaration only.

## `sources/llvm-project/clang/test/Modules/Inputs/PR27401/a.h`
Guarded trait fixtures `integral_constant`, `is_nothrow_default_constructible`, `is_nothrow_move_constructible`, plus `allocator`. Role is lightweight libc++-like base for vector/noexcept tests. Risk/study: builtin `__is_constructible` use is intentional.

## `sources/llvm-project/clang/test/Modules/Inputs/PR27401/b.h`
Includes `a.h` and defines `__vector_base`/`vector` using those traits in noexcept specifications; `GetUniquePtrType` instantiates `vector<char>`. Role is template/noexcept merge regression. Risk/study: default allocator template arg matters.

## `sources/llvm-project/clang/test/Modules/Inputs/PR27513/a.h`
Includes deep `b*.h` chain, defines inline `f()` using `basic_string<char>`, then includes `c.h`. Role is repeated template/import chain regression. Risk/study: many include layers are intentional.

## `sources/llvm-project/clang/test/Modules/Inputs/PR27513/b.h`
Includes `mystring.h`, `b1.h`, `b2.h`; aggregation layer in previous chain.

## `sources/llvm-project/clang/test/Modules/Inputs/PR27513/b1.h`
Includes `b11.h`; chain node only.

## `sources/llvm-project/clang/test/Modules/Inputs/PR27513/b11.h`
Includes `mystring.h` and `b111.h`; chain node.

## `sources/llvm-project/clang/test/Modules/Inputs/PR27513/b111.h`
Includes `mystring.h`, `b1111.h`, `b1112.h`; deeper chain to stress repeated imports.

## `sources/llvm-project/clang/test/Modules/Inputs/PR27513/b1111.h`
Includes `mystring.h`; leaf repeat include.

## `sources/llvm-project/clang/test/Modules/Inputs/PR27513/b1112.h`
Includes `mystring.h`; second leaf repeat include.

## `sources/llvm-project/clang/test/Modules/Inputs/PR27513/b2.h`
Includes `mystring.h`; sibling repeat include.

## `sources/llvm-project/clang/test/Modules/Inputs/PR27513/c.h`
Includes `mystring.h`; tail repeat include. Risk/study for the whole chain: extern-template/string destructor definitions must merge cleanly.

## `sources/llvm-project/clang/test/Modules/Inputs/PR27513/mystring.h`
Guarded `basic_string` stub with nested `_Alloc_hider`, destructor creating local hider, and `extern template class basic_string<char>;`. Role is repeated class-template/extern-template merge fixture. Risk/study: destructor body forces definition emission.

## `sources/llvm-project/clang/test/Modules/Inputs/PR27699/Subdir/a.h`
Includes `"streambuf"`; one side of identical-header pair in subdir. Role is path canonicalization/include deduplication.

## `sources/llvm-project/clang/test/Modules/Inputs/PR27699/Subdir/b.h`
Commented as identical to `a.h`, also includes `"streambuf"`. Same role: identical-but-distinct header handling.

## `sources/llvm-project/clang/test/Modules/Inputs/PR27739/DataInputHandler.h`
ROOT-like regression fixture defining custom `vector`, `TString`, `TreeInfo`, and `DataInputHandler` with `map<TString, vector<TreeInfo>>` plus `map<string,bool>`. Role is template lookup/deserialization through nested STL names. Risk/study: intentionally incomplete `map/string` dependencies via included `Types.h`.

## `sources/llvm-project/clang/test/Modules/Inputs/PR27739/Types.h`
Just includes `<map>`; dependency seed for prior file. Risk/study: makes `map` available before more complex declarations.

## `sources/llvm-project/clang/test/Modules/Inputs/PR27754/RConversionRuleParser.h`
Includes `algobase.h`, typedefs `true_type`, constructs it in `_Rb_tree` ctor, then includes `TSchemaType.h`. Role is typedef/template base merge regression. Risk/study: dependent typedef must remain visible across includes.

## `sources/llvm-project/clang/test/Modules/Inputs/PR27754/TMetaUtils.h`
Includes `RConversionRuleParser.h` and calls `true_type();` in `fn1`. Role is consumer that proves typedef availability survived module boundaries.

## `sources/llvm-project/clang/test/Modules/Inputs/PR27754/TSchemaType.h`
Includes `algobase.h` and derives `struct A` from `integral_constant<bool, true>`. Role is second use site for same primary template.

## `sources/llvm-project/clang/test/Modules/Inputs/PR27754/algobase.h`
Guarded declaration `template<typename _Tp, _Tp> struct integral_constant {};`. Tiny STL-trait stub used by the previous chain.

## `sources/llvm-project/clang/test/Modules/Inputs/PR27890/a.h`
Defines template function `values` using `__builtin_va_list` and class template `opt` with templated ctor. Role is parser/AST regression for variadics and templated constructors. Risk/study: `__builtin_va_list` presence is intentional.

## `sources/llvm-project/clang/test/Modules/Inputs/PR28332/TextualInclude.h`
Guarded declaration of `SmallVectorImpl` with destructor; explicitly textual include fixture. Risk/study: shared textual header across modules is the key.

## `sources/llvm-project/clang/test/Modules/Inputs/PR28332/a.h`
Includes `b.h`, defines class `A` with `SmallVector<char, 8>`, then includes `c.h`. Role is textual-header shadowing/merge regression. Risk/study: constructor privacy and post-include layout not important; repeated textual include is.

## `sources/llvm-project/clang/test/Modules/Inputs/PR28332/b.h`
Includes `TextualInclude.h` and defines template `SmallVector : SmallVectorImpl`. Role is primary template provider.

## `sources/llvm-project/clang/test/Modules/Inputs/PR28332/c.h`
Includes `TextualInclude.h`; repeated textual inclusion leaf. Risk/study: should not create duplicate definitions.

## `sources/llvm-project/clang/test/Modules/Inputs/PR28438/a.h`
Defines macro `FOO`; simple macro-state fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/PR28438/b1.h`
Defines `FOO` then includes `a.h`; tests duplicate macro definition through include chain.

## `sources/llvm-project/clang/test/Modules/Inputs/PR28438/b2.h`
Empty counterpart header in same regression. Role is absence/control.

## `sources/llvm-project/clang/test/Modules/Inputs/PR28752/Subdir1/b.h`
Includes `<vector>`, then defines template `A<T>` with static member `b` and its definition. Role is duplicate template/static-member merge fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/PR28752/Subdir1/c.h`
Same `A<T>::b` pattern without `<vector>` include. Companion for duplicate-entity merge.

## `sources/llvm-project/clang/test/Modules/Inputs/PR28752/a.h`
Includes `<vector>` only; shared dependency header for the previous pair.

## `sources/llvm-project/clang/test/Modules/Inputs/PR28794/LibAHeader.h`
Declares `size_t`, forward declaration of `BumpPtrAllocatorImpl`, and placement `operator new` template. Role is allocator/new lookup regression base. Risk/study: template parameter defaults are significant.

## `sources/llvm-project/clang/test/Modules/Inputs/PR28794/Subdir/Empty.h`
Empty header; presence-only in PR28794 setup.

## `sources/llvm-project/clang/test/Modules/Inputs/PR28794/Subdir/LibBHeader.h`
Includes `LibAHeader.h` and defines the matching placement `operator new` template body returning `0xdead`. Role is out-of-line template definition merge. Risk/study: dummy local `S` ensures nontrivial body.

## `sources/llvm-project/clang/test/Modules/Inputs/PR28812/Textual.h`
Guarded forward decl `VarStreamArray`, definition of `VarStreamArrayIterator` with converting ctor and `HasError{}` field. Role is textual-header duplication regression. Risk/study: inline field initializer and templated ctor are the semantics.

## `sources/llvm-project/clang/test/Modules/Inputs/PR28812/a.h`
Includes `Textual.h`; first textual consumer.

## `sources/llvm-project/clang/test/Modules/Inputs/PR28812/b.h`
Includes `Textual.h`; second textual consumer. Role/risk same: no duplicate AST corruption.

## `sources/llvm-project/clang/test/Modules/Inputs/PR31469/empty.h`
Comment says it triggers loading of module `M`; otherwise empty. Role is presence-only import trigger.

## `sources/llvm-project/clang/test/Modules/Inputs/PR31469/textual.h`
Defines libc++-like inline namespace `A::__1` with `allocator`, `list`, `__list_iterator`, `__list_imp`, and `f(list<_Tp>)`. Role is textual-header shadowing/inline-namespace merge regression. Risk/study: friend declarations inside `__list_iterator` are subtle.

## `sources/llvm-project/clang/test/Modules/Inputs/PR31469/textual_file_shadow.h`
Includes `textual.h`; wrapper used in shadowing tests. Risk/study: textual inclusion identity.

## `sources/llvm-project/clang/test/Modules/Inputs/Rmodule-import/A.h`
Includes `B.h`; part of chained import/reexport test graph.

## `sources/llvm-project/clang/test/Modules/Inputs/Rmodule-import/B.h`
Includes `C.h`; middle of same chain.

## `sources/llvm-project/clang/test/Modules/Inputs/Rmodule-import/C.h`
Empty leaf header. Role is chain terminus.

## `sources/llvm-project/clang/test/Modules/Inputs/Rmodule-import/D.h`
Empty separate leaf. Likely used as alternative module member/control.

## `sources/llvm-project/clang/test/Modules/Inputs/SameHeader/A.h`
Guarded empty-ish header for same-header-in-multiple-modules tests. Role is stable distinct header identity.

## `sources/llvm-project/clang/test/Modules/Inputs/SameHeader/B.h`
Guarded include of `C.h`; used where multiple modules see a shared header. Risk/study: include nesting matters.

## `sources/llvm-project/clang/test/Modules/Inputs/SameHeader/C.h`
Defines global `c`, struct `aaa`, and typedef’d `fd_set`; shared payload for same-header tests. Risk/study: concrete definitions make duplicate import issues visible.

## `sources/llvm-project/clang/test/Modules/Inputs/StdDef/include_again.h`
Includes `<stddef.h>`; simple repeated-include fixture. Risk/study: module handling of stddef reimports.

## `sources/llvm-project/clang/test/Modules/Inputs/StdDef/other.h`
Also includes `<stddef.h>`; sibling repeated-include fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/StdDef/ptrdiff_t.h`
Defines `__need_ptrdiff_t` then includes `<stddef.h>`; tests partial stddef needs-handling. Risk/study: macro contract with stddef module.

## `sources/llvm-project/clang/test/Modules/Inputs/StdDef/size_t.h`
Guarded typedef of `size_t`; small stddef-like payload. Role is modularized libc fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/System/usr/include/assert.h`
Defines `DARWIN_C_EXCLUDED 1`; fake system header used in module/system-header tests. Risk/study: name/path emulate Darwin.

## `sources/llvm-project/clang/test/Modules/Inputs/System/usr/include/dbl_max.h`
Defines `DBL_MAX __DBL_MAX__`; fake system constant header for imported-constant tests.

## `sources/llvm-project/clang/test/Modules/Inputs/System/usr/include/malloc.h`
Empty fake system header. Presence-only.

## `sources/llvm-project/clang/test/Modules/Inputs/System/usr/include/stdbool.h`
Commented stub that intentionally does not define `bool/true/false`; used to test module assumptions. Risk/study: incompleteness is intentional.

## `sources/llvm-project/clang/test/Modules/Inputs/System/usr/include/stdint.h`
Typedefs `my_awesome_nonstandard_integer_type`; fake system stdint payload. Role is checking imported names from system modules.

## `sources/llvm-project/clang/test/Modules/Inputs/System/usr/include/stdio.h`
Defines fake `FILE`, `fprintf`, and `__stderrp`; used by PCH/module system-header tests. Risk/study: minimal libc model.

## `sources/llvm-project/clang/test/Modules/Inputs/System/usr/include/stdlib.h`
Typedefs `size_t`; tiny fake stdlib. Role is system-header import fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/System/usr/include/tcl-private/header.h`
Defines `TCL_PRIVATE 1`; path-based private-header fixture under system include tree.

## `sources/llvm-project/clang/test/Modules/Inputs/System/usr/include/uses_other_constants.h`
`@import other_constants; #include <float.h>`; tests a system header depending on another imported constants module. Risk/study: mixed import/include layering.

## `sources/llvm-project/clang/test/Modules/Inputs/UseAfterFree/UseAfterFreePrivate.h`
`@import UseAfterFreePublic;` private header importing public one. Role is lifetime/use-after-free regression in module ownership. No local symbols.

## `sources/llvm-project/clang/test/Modules/Inputs/UseAfterFree/UseAfterFreePublic.h`
Defines ObjC interface `S1`; public payload for previous import test.

## `sources/llvm-project/clang/test/Modules/Inputs/all-product-headers.yaml`
VFS overlay YAML mapping framework private headers and modulemaps from build outputs to source locations. Important config: case-insensitive roots, `external-contents` paths. Role is product-header/modulemap path virtualization. Risk/study: YAML syntax and path commas are crucial.

## `sources/llvm-project/clang/test/Modules/Inputs/anon-namespace/a.h`
Declares `namespace N {}`; minimal namespace identity fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/anon-namespace/b1.h`
Declares `namespace N {}` plus anonymous namespace inside `N`; tests anonymous-namespace merging across headers. Risk/study: visibility/ODR around anonymous scopes.

## `sources/llvm-project/clang/test/Modules/Inputs/anon-namespace/b2.h`
Includes `a.h` then redeclares `namespace N {}`; companion merge fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/anon-namespace/c.h`
Another bare `namespace N {}`; likely control for merge comparisons.

## `sources/llvm-project/clang/test/Modules/Inputs/anon-redecl/a.h`
Defines `struct X` with anonymous union and inline accessor `a(X)`. Role is anonymous-member redeclaration merge fixture. Risk/study: anonymous union layout/lookup.

## `sources/llvm-project/clang/test/Modules/Inputs/anon-redecl/b.h`
Same `struct X` pattern with accessor `b(X)`; second source of same anonymous members. Risk/study: merging identical anonymous unions.

## `sources/llvm-project/clang/test/Modules/Inputs/anon-redecl/c1.h`
Includes `a.h` and `b.h`; aggregation that should merge those definitions cleanly.

## `sources/llvm-project/clang/test/Modules/Inputs/anon-redecl/c2.h`
Defines same `struct X` pattern with accessor `c(X)`; third comparison point for anonymous-redecl tests.

## `sources/llvm-project/clang/test/Modules/Inputs/asm-goto/a.h`
Defines `foo()` using `asm goto` and label `indirect`; fixture for GNU asm-goto parsing inside modules. Risk/study: label/control-flow serialization.

## `sources/llvm-project/clang/test/Modules/Inputs/at-import-in-framework-header/A.framework/Headers/A.h`
Framework header with `@import B; int foo(void);`; tests module imports inside framework headers. Risk/study: import placement within modular headers.

## `sources/llvm-project/clang/test/Modules/Inputs/attr-unavailable/oneA.h`
Declares ObjC interface `C` with unavailable methods `method2/3`. Role is availability lookup across modules/categories. Risk/study: exact method names matter.

## `sources/llvm-project/clang/test/Modules/Inputs/attr-unavailable/oneB.h`
Imports `oneA` and declares interface `D -method2`; used to compare unavailable vs available declarations by selector.

## `sources/llvm-project/clang/test/Modules/Inputs/attr-unavailable/oneC.h`
Declares interface `E -method3`; third availability participant.

## `sources/llvm-project/clang/test/Modules/Inputs/attr-unavailable/two.h`
Declares interfaces `A` and `B`, with `B -method1` unavailable. Role is selector-availability conflict fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/auto-import-unavailable/missing_header/not_missing.h`
Empty header present beside intentionally missing siblings; role is auto-import fallback fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/auto-import-unavailable/missing_requirement.h`
Empty header representing an unavailable requirement path. Risk/study: absence/presence relative to module requirements is the point.

## `sources/llvm-project/clang/test/Modules/Inputs/auto-import-unavailable/nonrequired_missing_header/not_missing.h`
Another empty present header for optional-missing-header scenarios.

## `sources/llvm-project/clang/test/Modules/Inputs/auto-import-unavailable/nonrequired_missing_header/requires_feature_you_dont_have.h`
Empty header whose filename documents unmet feature; used in optional availability tests.

## `sources/llvm-project/clang/test/Modules/Inputs/autolink-sub.h`
Declares `int autolink_sub(void);`; autolink module payload.

## `sources/llvm-project/clang/test/Modules/Inputs/autolink-sub2.h`
Declares `int autolink_sub2(void);`; sibling autolink payload.

## `sources/llvm-project/clang/test/Modules/Inputs/autolink-sub3.h`
Declares `int autolink_sub3(void);`; third autolink leaf.

## `sources/llvm-project/clang/test/Modules/Inputs/autolink.h`
Declares `extern int autolink;`; top-level autolink symbol fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/autoload-subdirectory/a.h`
Includes `b.h`, defines class `foo` with trivial ctor/dtor and members `x,y`; used in autoload-subdirectory tests. Risk/study: cross-subdir header loading.

## `sources/llvm-project/clang/test/Modules/Inputs/autoload-subdirectory/b.h`
Defines empty class `bar`; dependency leaf for prior file.

## `sources/llvm-project/clang/test/Modules/Inputs/autoload-subdirectory/c.h`
Defines class `nyan` like `foo`; sibling file in subdirectory autoload tests.

## `sources/llvm-project/clang/test/Modules/Inputs/available-is-better/available-is-better.h`
Pragma-once header with `int available;`; availability-name resolution fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/bad-private-include/Bad.framework/Headers/Bad.h`
Public header importing `<Bad/Shared.h>` even though shared header is private. Role is bad private-include diagnostic test. Risk/study: path policy violation is intentional.

## `sources/llvm-project/clang/test/Modules/Inputs/bad-private-include/Bad.framework/PrivateHeaders/BadPrivate.h`
Private header also importing `<Bad/Shared.h>`; companion to public/private include policy tests.

## `sources/llvm-project/clang/test/Modules/Inputs/bad-private-include/Bad.framework/PrivateHeaders/Shared.h`
Defines `struct SomeDecl { int x; };`; private payload that should not leak via public includes.

## `sources/llvm-project/clang/test/Modules/Inputs/builtin-headers/c++/stdint.h`
Guarded wrapper doing `#include_next <stdint.h>`; C++ builtin-header indirection fixture. Risk/study: include cycle handling.

## `sources/llvm-project/clang/test/Modules/Inputs/builtin-headers/complex.h`
Empty stub “required by tgmath.h”; presence-only builtin-header fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/builtin-headers/float.h`
Empty fake `float.h`. Role is builtin header coverage.

## `sources/llvm-project/clang/test/Modules/Inputs/builtin-headers/inttypes.h`
Guarded fake `inttypes.h` including `<stdint.h>` with comments about cstd/cpp_stdint include cycles. Role is cycle-avoidance regression. Risk/study: `include_next` interactions matter.

## `sources/llvm-project/clang/test/Modules/Inputs/builtin-headers/limits.h`
Empty fake `limits.h`. Presence only.

## `sources/llvm-project/clang/test/Modules/Inputs/builtin-headers/math.h`
Empty stub required by `tgmath.h`; presence only.

## `sources/llvm-project/clang/test/Modules/Inputs/builtin-headers/stdint.h`
Defines many integer typedefs for fake builtin `stdint.h`, including least/fast/intptr/intmax and unwind-related types. Role is foundational builtin-module payload. Risk/study: enough typedefs must exist for downstream headers/tests.

## `sources/llvm-project/clang/test/Modules/Inputs/builtin.h`
Defines global `i`, pointer `p`, and uses constant-string builtins `__builtin___CFStringMakeConstantString` / `__builtin___NSStringMakeConstantString`. Role is builtin function/module import fixture. Risk/study: global definitions plus builtin calls are intentional.

## `sources/llvm-project/clang/test/Modules/Inputs/builtin_sub.h`
Defines `getBos1` using `__builtin_object_size(p, 0)` and macro `IS_CONST`. Role is builtin propagation to submodules. Risk/study: depends on `p` from `builtin.h`.

## `sources/llvm-project/clang/test/Modules/Inputs/c-header-bad.h`
Intentionally malformed C header with unmatched `}` and `extern "C" {`; used to test diagnostic recovery from bad C headers in C++ modular contexts. Risk/study: brokenness is required.

## `sources/llvm-project/clang/test/Modules/Inputs/c-header.h`
Declares `int f(void);`; minimal C header baseline for C/C++ import tests.

## `sources/llvm-project/clang/test/Modules/Inputs/category_bottom.h`
Imports `category_left`, defines category `Foo(Bottom)`, then imports `category_right` and defines `LeftFoo(Bottom)`. Role is category merge order across imports. Risk/study: import sequence affects visible categories/protocols.

## `sources/llvm-project/clang/test/Modules/Inputs/category_left.h`
Imports `category_top`, adds categories `Foo(Left)` and duplicate `Foo(Duplicate)`, and declares `LeftFoo`. Role is category duplication and additional class declaration fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/category_left_sub.h`
Defines `Foo(LeftSub)<P1>`, protocol `P3`, and `Foo(LeftP3)<P3>`. Role is category/protocol merge across subheaders.

## `sources/llvm-project/clang/test/Modules/Inputs/category_other.h`
Imports `category_top` and declares `Foo(Other)`; simple extra category contributor.

## `sources/llvm-project/clang/test/Modules/Inputs/category_right.h`
Imports `category_top`, includes `category_right_sub.h`, and declares `Foo(Right1/Right2/Duplicate)`. Role is additional categories plus duplicate-category handling.

## `sources/llvm-project/clang/test/Modules/Inputs/category_right_sub.h`
Adds `Foo(RightSub)<P2>` with property, class extension exposing ivar, protocol `P4`, `Foo(LeftP4)<P4>`, and hidden extension property. Role is rich category/extension merge fixture. Risk/study: hidden extension visibility matters.

## `sources/llvm-project/clang/test/Modules/Inputs/category_top.h`
Defines base `Foo`, top-level categories `Top/Top2/Top3`, and protocols `P1`, `P2`, forward `P3,P4`. Role is root ObjC category/protocol fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/check-for-sanitizer-feature/check.h`
Macro `HAS_ASAN` based on `__has_feature(address_sanitizer)`. Role is feature-test modular header. Risk/study: compile flags determine API.

## `sources/llvm-project/clang/test/Modules/Inputs/class-extension/a-private.h`
Imports `a.h` and `a-proto.h`, then defines class extension `A () <AProto>`. Role is ObjC class-extension merge fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/class-extension/a-proto.h`
Defines protocols `NSObject` and `AProto` with properties `p0/p1`. Role is protocol payload for class-extension test.

## `sources/llvm-project/clang/test/Modules/Inputs/class-extension/a.h`
Defines `NSObject` and subclass `A`; public side of class-extension test.

## `sources/llvm-project/clang/test/Modules/Inputs/codegen-flags/foo.h`
Guarded empty `struct foo` and inline `f1`; used in codegen-flags module tests. Risk/study: small surface isolates codegen-flag effects.

## `sources/llvm-project/clang/test/Modules/Inputs/codegen-flags/use.cpp`
Includes `foo.h` and uses `f1` plus `foo f;`; consumer proving imported inline/function/type codegen. Risk/study: no complexity by design.

## `sources/llvm-project/clang/test/Modules/Inputs/codegen-nodep/foo.h`
Defines template `foot`, inline `foo`, template `bart`, and `struct bar`; payload for codegen-without-dependency tests. Risk/study: several entities should not force unnecessary emission.

## `sources/llvm-project/clang/test/Modules/Inputs/codegen-opt/bar.h`
Includes `foo.h` and defines inline `bar() { foo(); }`; aggregation for optimization/codegen import tests.

## `sources/llvm-project/clang/test/Modules/Inputs/codegen-opt/foo.h`
Defines declarations/inlines `f1`, `f2`, `foo`, `foo2`, and non-inline `foo_ext`. Role is codegen optimization/import fixture with local statics and static functions. Risk/study: emission decisions are the point.

## `sources/llvm-project/clang/test/Modules/Inputs/codegen-opt/use.cpp`
Includes `bar.h` and calls `bar()` from `main`; consumer for previous codegen-opt header. Risk/study: optimized emission of imported inline code.

## `sources/llvm-project/clang/test/Modules/Inputs/codegen/foo.h`
Rich codegen fixture: varargs inline `f1`, nontrivial destructor types, implicit-dtor uses, templated `inst`, explicit declaration-only instantiation trigger, always-inline function, and file-scope `asm("narf")`. Role is module codegen emission coverage. Risk/study: many entities test declaration-vs-definition emission boundaries.

## `sources/llvm-project/clang/test/Modules/Inputs/codegen/use.cpp`
Consumer that instantiates implicit dtors, calls `inst<int>()`, and uses `always_inl()`. Role is imported definition/codegen verification. Risk/study: distinguishes modular from non-modular use.

## `sources/llvm-project/clang/test/Modules/Inputs/crash-recovery/Frameworks/A.framework/Headers/A.h`
Includes `<B/B.h>`; one node in crash-recovery framework import chain. No local symbols.

## `sources/llvm-project/clang/test/Modules/Inputs/crash-recovery/Frameworks/B.framework/Headers/B.h`
Empty header; leaf in previous chain.

## `sources/llvm-project/clang/test/Modules/Inputs/crash-recovery/Frameworks/I.framework/Headers/I.h`
Imports `<A/A.h>`; higher-level framework chain for crash recovery. Risk/study: recursive module load recovery.

## `sources/llvm-project/clang/test/Modules/Inputs/crash-recovery/usr/include/pthread.h`
Includes `"pthread/pthread_impl.h"`; fake system include tree for recovery tests.

## `sources/llvm-project/clang/test/Modules/Inputs/crash-recovery/usr/include/pthread/pthread_impl.h`
Defines `_PTHREAD_MUTEX_SIG_init`; fake nested system header.

## `sources/llvm-project/clang/test/Modules/Inputs/crash-recovery/usr/include/pthread_impl.h`
Defines same macro at alternate path; used to exercise shadowing/lookup in recovery.

## `sources/llvm-project/clang/test/Modules/Inputs/crash-recovery/usr/include/stdio.h`
Fake `FILE`, `fprintf`, `__stderrp`; used in recovery/system-module tests.

## `sources/llvm-project/clang/test/Modules/Inputs/crash-recovery/usr/include/tcl-private/header.h`
Defines `TCL_PRIVATE 1`; path fixture in crash-recovery system include tree.

## `sources/llvm-project/clang/test/Modules/Inputs/crash-typo-correction-visibility/module.h`
Declares `struct member;`; tiny payload for typo-correction visibility crash regression. Risk/study: incomplete type only.

## `sources/llvm-project/clang/test/Modules/Inputs/crash.h`
`#pragma clang __debug crash`; explicit crash trigger fixture. Risk/study: never “fix”; this deliberately forces internal crash paths.

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-decls-imported.h`
Large C++ declarations fixture: friends, nontrivial constructors, `operator new[]`, virtuals, typedef’d anonymous structs, aliases, inheriting ctors, virtual bases. Role is imported-declaration merge/linkage tests. Risk/study: many entities intentionally probe linkage/name-for-linkage rules.

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-decls-merged.h`
Companion header re-declaring many entities from `cxx-decls-imported.h` plus globals/instances. Role is cross-module merge consistency. Risk/study: matching layout/linkage is critical.

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-decls-premerged.h`
Declares `ExternCFunction` then includes `cxx-decls-imported.h`; seed for premerged declaration scenarios.

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-decls-unimported.h`
Declares global `operator delete(void*)`; unimported declaration used to probe visibility/linkage after module imports.

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-dtor/a.h`
Declares `struct X { X(); virtual ~X(); };`; base for dtor merge tests.

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-dtor/b.h`
Defines inline `X::~X(){}` for a repeated `struct X`, then includes `a.h`; role is destructor definition merge ordering regression.

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-header.h`
Guarded inline `int f() { return 0; }`; generic C++ header import baseline.

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-inline-namespace-b.h`
Imports `cxx_inline_namespace` then defines `struct X::Y::Z` method taking `Elaborated`. Role is inline-namespace and elaborated-type resolution fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-inline-namespace.h`
Defines `std::__1` inline namespaces plus `X::Y::Z` forward decl. Role is imported inline-namespace baseline. Risk/study: duplicate inline-namespace openings across headers.

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-irgen-left.h`
Includes `cxx-irgen-top.h`, creates global `S<int> s`, instantiates `min`, `CtorInit`, special-member cases, and operator-delete lookups. Role is left half of IRGen/import merge test. Risk/study: declaration vs definition instantiation boundaries.

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-irgen-right.h`
Includes same top header and triggers different special-member definitions/move constructors in `create_right()`. Role is right-half counterpart, ensuring combined imports merge correctly.

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-irgen-top.h`
Core IRGen fixture with template `S`, `min`, `CtorInit`, implicit special member structs, operator delete lookup structs, and inline-method classes. Role is common declaration set for left/right module imports. Risk/study: explicit instantiation declarations and operator-delete lookup are subtle.

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-linkage-cache.h`
Inline namespace `D` with templated `U` having friend `f`, plus explicit instantiation `U<int>`. Role is linkage-computation-before-full-load crash regression. Risk/study: friend linkage in inline namespaces.

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-lookup/a.h`
Declares `namespace llvm { class GlobalValue; }`; basic lookup seed.

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-lookup/b.h`
Repeats `GlobalValue` then includes `y.h`; lookup/merge chain node.

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-lookup/c1.h`
Includes `a.h` and `b.h`; aggregation for lookup merge regression.

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-lookup/c2.h`
Independently declares `GlobalValue`; control for merged-name lookup.

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-lookup/na.h`
Defines `N::S` with friend `foo`; dependent/friend lookup fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-lookup/nb.h`
Declares `namespace N { extern int n; }`; namespace merge companion.

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-lookup/x.h`
Declares template `allocator` and virtual-returning `X::f()`. Role is dependent-type lookup base.

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-lookup/y.h`
Includes `x.h`, declares `llvm::ulittle32_t` and `allocator<ulittle32_t>* x`. Role is consuming dependent allocator name across namespaces.

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-many-overloads.h`
Massive overload set `N::f(X<0>)` through `X<2000>)`; stress test for overload storage, lookup, and serialization. Risk/study: quantity is the feature.

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-templates-a.h`
One half of a broad template-merge fixture: overloaded templates, partial/explcit specializations, ADL/deferred lookup, enum uses, alias templates, anonymous decls, and injected-class-name tests. Depends on `cxx_templates_common`; role is cross-module template-merging baseline. Risk/study: nearly every construct is there to probe delayed lookup or specialization merging.

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-templates-b-impl.h`
Defines `DefinedInBImpl`, imports common templates, explicitly instantiates/specializes `TemplateInstantiationVisibility`. Role is implementation submodule consumed by `cxx-templates-b.h`. Risk/study: extern-template vs explicit-template visibility.

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-templates-b.h`
Second half of the template-merge fixture: alternative overload definitions, `UseDefinedInBImpl`, friend template redeclaration, additional specializations, alias template reuse, anonymous decls, and import of `cxx_templates_a`. Risk/study: exercises indirect delayed lookup and cross-import specialization merging.

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-templates-c.h`
Additional partial/explcit specializations, definitions for `MergeTemplateDefinitions::g`, anonymous union member template, and injected-class-name type `C`. Role is third template-merge participant.

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-templates-common.h`
Shared template fixture defining `SomeTemplate`, `DefinedInCommon`, `CommonTemplate::E`, `Std::WithFriend`, `TemplateInstantiationVisibility`, `Outer::Inner`, `WithPartialSpecialization`, `WithExplicitSpecialization`, `WithImplicitSpecialMembers`, alias-template and anonymous-decls helpers, plus `hidden_specializations`. Role is the central dependency for all `cxx-templates-*` headers. Risk/study: many later tests assume exact template names and enum values.

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-templates-d.h`
Imports common templates, instantiates `WithAnonymousDecls<char>`, and adds injected-class-name type `D`. Small extra participant in template merge tests.

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-templates-textual.h`
Defines `MergeClassTemplateSpecializations_basic_string` and alias typedef; textual include for common template tests. Risk/study: textual inclusion is intentional.

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-templates-unimported.h`
Defines explicit/partial/member specializations under `hidden_specializations` plus `use_stuff()` instantiations. Role is unimported specialization visibility regression. Risk/study: specializations should remain hidden unless patterns are visible.

## `sources/llvm-project/clang/test/Modules/Inputs/cxx17/decls.h`
Declares `MergeExceptionSpec` with destructor in unevaluated exception-spec context. Role is C++17 exception-spec merge regression.

## `sources/llvm-project/clang/test/Modules/Inputs/cxx17/unimported.h`
Defines deduction guide `DeductionGuide() -> DeductionGuide<int>;`; unimported C++17 feature fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/cxx20/decls.h`
Empty C++20 decls fixture; presence only.

## `sources/llvm-project/clang/test/Modules/Inputs/cxx20/unimported.h`
Defines structured binding `static auto [a, b] = Q();` inside namespace. Role is hidden/unimported C++20 feature regression.

## `sources/llvm-project/clang/test/Modules/Inputs/decl.h`
Forward declares ObjC `A` and typedef’d `struct B`; simple decl-import fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/decl2.h`
Forward declares ObjC `A`; minimal companion.

## `sources/llvm-project/clang/test/Modules/Inputs/declare-use/a.h`
Guarded `const int a = 2;`; one module leaf in direct-use dependency tests.

## `sources/llvm-project/clang/test/Modules/Inputs/declare-use/b.h`
Guarded `const int b = 3;`; sibling leaf.

## `sources/llvm-project/clang/test/Modules/Inputs/declare-use/c.h`
Includes `a.h` and `b.h`, defines `const int c = a+b;`; tests direct dependency propagation.

## `sources/llvm-project/clang/test/Modules/Inputs/declare-use/d.h`
Same as `c.h` but defines `d`; used to distinguish direct vs indirect module use.

## `sources/llvm-project/clang/test/Modules/Inputs/declare-use/e.h`
Uses macro `HEADER "a.h"` plus `b.h` to define `e = a*b`; tests macro-based include tracking.

## `sources/llvm-project/clang/test/Modules/Inputs/declare-use/f.h`
Includes `a.h` and `b.h`, defines `f = a+b`; another consumer variant.

## `sources/llvm-project/clang/test/Modules/Inputs/declare-use/g.h`
Includes `c.h` and `g1.h`, defines `g1 = aux_g*c*7;`; tests allowed direct use from imported module plus local header.

## `sources/llvm-project/clang/test/Modules/Inputs/declare-use/g1.h`
Defines `int aux_g = 11;`; leaf payload for `g.h`.

## `sources/llvm-project/clang/test/Modules/Inputs/declare-use/h.h`
Includes `c.h`, problematic `d.h`, `h1.h`, and defines `h1 = aux_h*c*7*d;`; expected-error documents indirect-use violation. Role is negative direct-declare-use test.

## `sources/llvm-project/clang/test/Modules/Inputs/declare-use/h1.h`
Defines `int aux_h = 13;`; local payload for prior negative test.

## `sources/llvm-project/clang/test/Modules/Inputs/declare-use/i.h`
Defines `int aux_i = 13;`; extra leaf for direct-use scenarios.

## `sources/llvm-project/clang/test/Modules/Inputs/declare-use/j.h`
Macro-heavy include test using `ALLOWED_INC` and generated `HDR(a)` include, then `const int j = a * a + b;`. Role is macro-expanded include path tracking. Risk/study: expected-no-diagnostics is the contract.

## `sources/llvm-project/clang/test/Modules/Inputs/declare-use/k.h`
Conditionally defines `const int k = 42` only if `GIMME_A_K`; config-sensitive header for direct-use tests.

## `sources/llvm-project/clang/test/Modules/Inputs/declare-use/l.h`
Conditionally defines `const int l = 42` only if `GIMME_AN_L`; same role.

## `sources/llvm-project/clang/test/Modules/Inputs/declare-use/m.h`
Conditionally defines `const int m = 42` only if `GIMME_AN_M`; same role.

## `sources/llvm-project/clang/test/Modules/Inputs/declare-use/m2.h`
Includes `m.h`; wrapper to test conditional exported headers.

## `sources/llvm-project/clang/test/Modules/Inputs/declare-use/s.h`
Empty header in direct-use suite. Presence-only.

## `sources/llvm-project/clang/test/Modules/Inputs/declare-use/sub.h`
Guarded `const int sub = 42;`; simple submodule payload.

## `sources/llvm-project/clang/test/Modules/Inputs/declare-use/textual.h`
Includes `a.h`; textual-header participant in declare-use tests.

## `sources/llvm-project/clang/test/Modules/Inputs/def-include.h`
Defines `struct B { int b1; };`; included before ObjC/C++ declarations in `def.h`. Role is shared definition fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/def.h`
Includes `def-include.h`, defines ObjC classes `A`, `Def`, plus C++ `Def2` and `Def3NS::Def3` under `__cplusplus`. Role is mixed-language definition import fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/deferred-lookup/a.h`
Declares `namespace N { int f(int); }`; lookup seed.

## `sources/llvm-project/clang/test/Modules/Inputs/deferred-lookup/b.h`
Defines template `N::A` with friend `f(A)`, repeats `f(int)`, includes `a.h`, and inline `g()` calling `f(N::A<int>())`. Role is deferred ADL/friend lookup regression. Risk/study: friend should participate after merging.

## `sources/llvm-project/clang/test/Modules/Inputs/dependency-gen-included.h`
Includes `dependency-gen-included2.h` and defines `g()`. Role is header-dependency-generation fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/dependency-gen-included2.h`
Guarded definition `h()`. Role is nested dependency target.

## `sources/llvm-project/clang/test/Modules/Inputs/dependency-gen.h`
Includes `dependency-gen-included.h` and defines `f()` calling `g()` and `h()`. Role is top-level depgen fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/diag_flags.h`
Defines macro `pragma` expanding to diagnostic push/error/pop pragmas, then `struct Padded { char x; int y; };`. Role is pragma-state serialization fixture. Risk/study: macro-generated pragmas are central.

## `sources/llvm-project/clang/test/Modules/Inputs/diag_pragma.h`
Defines `DIAG_PRAGMA_MACRO`, globally ignores `-Wparentheses`, and in C++ ignores `-Wstring-plus-int` around templated functions `f/g`. Role is diagnostic-pragma state import test. Risk/study: pragma scoping across modules.

## `sources/llvm-project/clang/test/Modules/Inputs/diagnose-missing-import/a.h`
ObjC header with forward `NSString`, string constant `xyzRiskyCloseOpenParam`, and inline `XYZLogEvent`. Role is missing-import diagnostic fixture. Risk/study: intentionally incomplete definitions trigger visibility diagnostics.

## `sources/llvm-project/clang/test/Modules/Inputs/diamond.h`
`@import diamond_bottom;`; top of diamond-import graph. No local symbols.

## `sources/llvm-project/clang/test/Modules/Inputs/diamond_bottom.h`
Imports `diamond_left/right` and declares `char bottom(char *x);`; lower node of diamond graph.

## `sources/llvm-project/clang/test/Modules/Inputs/diamond_left.h`
Declares `top_left_before`, imports `diamond_top`, declares `left`, `top_left`, `left_and_right`. Role is left branch of diamond import.

## `sources/llvm-project/clang/test/Modules/Inputs/diamond_right.h`
Imports `diamond_top`, declares `right`, and defines `struct left_and_right`. Role is right branch causing name/type interactions.

## `sources/llvm-project/clang/test/Modules/Inputs/diamond_top.h`
Declares `top`, `top_left`, `top_left_before`; common dependency at top of diamond. Risk/study: merged declarations across branches.

## `sources/llvm-project/clang/test/Modules/Inputs/double-quotes/A.framework/Headers/A.h`
Public framework header including `"A0.h"`, `"B.h"`, `"X.h"`, then declaring `foo()`. Role is quoted-include resolution across framework/non-framework/hmap inputs.

## `sources/llvm-project/clang/test/Modules/Inputs/double-quotes/A.framework/Headers/A0.h`
Comment-only leaf header under framework. Presence distinguishes include origin.

## `sources/llvm-project/clang/test/Modules/Inputs/double-quotes/B.h`
Comment-only non-framework header. Used to verify quoted include search order.

## `sources/llvm-project/clang/test/Modules/Inputs/double-quotes/NotAFramework/Headers/Headers/Thing1.h`
Includes `"Thing2.h"`; nested headers-in-Headers path fixture for quote resolution.

## `sources/llvm-project/clang/test/Modules/Inputs/double-quotes/NotAFramework/Headers/Headers/Thing2.h`
Empty file; leaf for prior include.

## `sources/llvm-project/clang/test/Modules/Inputs/double-quotes/X.framework/Headers/X.h`
Comment-only framework header. Role is quote/hmap resolution target.

## `sources/llvm-project/clang/test/Modules/Inputs/double-quotes/a.hmap.json`
Header map mapping `"A.h"` to `"A/A.h"`. Role is alternate quote include resolution config.

## `sources/llvm-project/clang/test/Modules/Inputs/double-quotes/flat-header-path/Z.h`
Imports `"B.h"`; flat-header-path fixture used with VFS overlay `z.yaml`. Risk/study: shared quoted include from synthetic framework root.

## `sources/llvm-project/clang/test/Modules/Inputs/double-quotes/x.hmap.json`
Header map mapping `"X.h"` to `"X/X.h"`. Companion config to `a.hmap.json`.

## `sources/llvm-project/clang/test/Modules/Inputs/double-quotes/z.yaml`
VFS overlay synthesizing `Z.framework` headers/modules around flat-header-path files. Role is framework quote-include resolution via virtual filesystem. Risk/study: external-content paths and `module.modulemap` mapping are key.

## `sources/llvm-project/clang/test/Modules/Inputs/dummy.h`
Defines `struct Dummy` and malformed-looking extern declarations `*dummy1, *dummy2, *dummy3`; used to alter local/global decl IDs for debug tests. Risk/study: odd syntax is intentional test scaffolding.

## `sources/llvm-project/clang/test/Modules/Inputs/elaborated-type-structs.h`
Declares forward `S1`, definitions for `S2` and `S3`. Role is elaborated-type merge fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/elsewhere/c-header-indirect.h`
Includes `"c-header.h"`; wrapper used when header is reached indirectly from another directory.

## `sources/llvm-project/clang/test/Modules/Inputs/empty.h`
Completely empty generic placeholder header.

## `sources/llvm-project/clang/test/Modules/Inputs/empty/empty.h`
Commented “intentionally left empty”; same role as above but different path identity.

## `sources/llvm-project/clang/test/Modules/Inputs/error/error.h`
Intentionally broken ObjC header: `#pragma mark`, `@import undefined`, undefined types in interface, stray `undefined` tokens. Role is module-build error propagation fixture. Risk/study: brokenness is deliberate.

## `sources/llvm-project/clang/test/Modules/Inputs/error/use_error_a.h`
Imports broken `error` module and declares `funca(Error*)`; consumer for error-recovery tests.

## `sources/llvm-project/clang/test/Modules/Inputs/error/use_error_b.h`
Imports same broken module and declares `funcb(Error*)`; second consumer.

## `sources/llvm-project/clang/test/Modules/Inputs/exclude-header/x/a.h`
Typedefs `int a;`; header that should remain included while sibling excluded header errors. Role is exclude-header module-map fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/exclude-header/x/bad.h`
`#error bad`; intentionally excluded header. Risk/study: if included, the test is failing as designed.

## `sources/llvm-project/clang/test/Modules/Inputs/exclude-header/y/b.h`
Typedefs `int b;`; second allowed header in exclusion tests.

## `sources/llvm-project/clang/test/Modules/Inputs/explicit-build-diags/a.h`
Declares deprecated function `a()`. Role is explicit module-build diagnostics fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/explicit-build-inferred/frameworks/Inferred.framework/Headers/Inferred.h`
Typedefs `int inferred;`; simple inferred-framework payload for explicit build tests.

## `sources/llvm-project/clang/test/Modules/Inputs/explicit-build-overlap/a.h`
Defines `struct A {};`; used where one module textual-includes the same header another exports normally.

## `sources/llvm-project/clang/test/Modules/Inputs/explicit-build-overlap/b.h`
Defines `struct B {};`; second header in overlap test.

## `sources/llvm-project/clang/test/Modules/Inputs/explicit-build-overlap/def.map`
Module map defining `module a` with textual `a.h` and `module b` with `a.h` plus `b.h`. Role is overlapping-header ownership fixture. Risk/study: textual-vs-normal header treatment is key.

## `sources/llvm-project/clang/test/Modules/Inputs/explicit-build-overlap/use.map`
Module map `use` that `use a`; consumer map for prior overlap config.

## `sources/llvm-project/clang/test/Modules/Inputs/explicit-build-prefer-self/a.h`
Includes `x.h`; one header in explicit-build prefer-self tests. Risk/study: self header should win over reused dependencies.

## `sources/llvm-project/clang/test/Modules/Inputs/explicit-build-prefer-self/b.h`
Also includes `x.h`; sibling for same preference test.

## `sources/llvm-project/clang/test/Modules/Inputs/explicit-build-prefer-self/x.h`
Empty shared header. Role is overlap payload.

## `sources/llvm-project/clang/test/Modules/Inputs/explicit-build/a.h`
Errors unless building module `a` or PCH, then defines `const int a = 1;`. Role is verifying `__building_module(a)` macro during explicit builds. Risk/study: macro state is the contract.

## `sources/llvm-project/clang/test/Modules/Inputs/explicit-build/b.h`
Includes `a.h`, errors unless building module `b`, then defines `const int b = 2;`. Role is module-specific macro-state propagation.

## `sources/llvm-project/clang/test/Modules/Inputs/explicit-build/c.h`
Includes `b.h`, errors unless building module `c`, then defines `const int c = 3;`. Role is chained explicit-build verification.

## `sources/llvm-project/clang/test/Modules/Inputs/explicit-build/d.h`
Empty extra header in explicit-build suite. Presence-only.

## `sources/llvm-project/clang/test/Modules/Inputs/exportas-link/OtherKit.framework/Headers/OtherKit.h`
Umbrella header importing `SomeKitCore`, and optionally `SomeKit` under `F`. Role is `export_as` / autolink dependency fixture. Risk/study: conditional import tests link metadata propagation.

## `sources/llvm-project/clang/test/Modules/Inputs/exportas-link/SomeKit.framework/Headers/SKWidget.h`
Delegates to `<SomeKitCore/SKWidget.h>`; wrapper header testing re-exported symbol ownership.

## `sources/llvm-project/clang/test/Modules/Inputs/exportas-link/SomeKit.framework/Headers/SomeKit.h`
Umbrella header importing `SKWidget.h`; content intentionally distinct from sibling umbrellas to avoid accidental identical-file effects. Role is re-export/autolink fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/exportas-link/SomeKitCore.framework/Headers/SKWidget.h`
Defines ObjC interface `SKWidget -someObjCMethod;`; core payload type.

## `sources/llvm-project/clang/test/Modules/Inputs/exportas-link/SomeKitCore.framework/Headers/SomeKitCore.h`
Umbrella header importing `SKWidget.h`; core framework umbrella for export-as tests.

## `sources/llvm-project/clang/test/Modules/Inputs/framework-public-includes-private/A.framework/Headers/A.h`
Public header including private `<A/APriv.h>`, quoted `"APriv2.h"`, and `<Z/Z.h>`, then declaring `foo`. Role is diagnostics for public headers reaching private headers. Risk/study: inclusion policy violations are intentional.

## `sources/llvm-project/clang/test/Modules/Inputs/framework-public-includes-private/A.framework/PrivateHeaders/APriv.h`
Comment-only private header; one forbidden include target.

## `sources/llvm-project/clang/test/Modules/Inputs/framework-public-includes-private/A.framework/PrivateHeaders/APriv2.h`
Comment-only second private header; tests quoted include path into private area.

## `sources/llvm-project/clang/test/Modules/Inputs/framework-public-includes-private/a.hmap.json`
Header map exposing `A.h` and `APriv2.h`; config for private/public quote-resolution tests.

## `sources/llvm-project/clang/test/Modules/Inputs/framework-public-includes-private/flat-header-path/Z.h`
Imports `"ZPriv.h"`; flat synthetic framework public header that reaches private header.

## `sources/llvm-project/clang/test/Modules/Inputs/framework-public-includes-private/flat-header-path/ZPriv.h`
Comment-only private leaf for synthetic `Z.framework`.

## `sources/llvm-project/clang/test/Modules/Inputs/framework-public-includes-private/z.hmap.json`
Header map exposing `ZPriv.h` under `Z`; companion config for prior framework-public/private test.

## `sources/llvm-project/clang/test/Modules/Inputs/framework-public-includes-private/z.yaml`
VFS overlay creating synthetic `Z.framework` with public/private headers and public/private modulemaps. Role is private-header reachability through virtualized frameworks. Risk/study: `use-external-names: false` is important.

## `sources/llvm-project/clang/test/Modules/Inputs/getSourceDescriptor-crash/h1.h`
`#pragma once`; minimal header for getSourceDescriptor crash regression. Presence only.

## `sources/llvm-project/clang/test/Modules/Inputs/glob-delete-with-virtual-dtor/glob-delete-with-virtual-dtor.h`
Defines classes `H` and `S` with class-specific `operator delete` and virtual dtors; `in_h_tests` uses `::delete` on `H*`. Role is global-delete lookup with virtual-dtor fixture. Risk/study: distinction between global and class delete is the bug surface.

## `sources/llvm-project/clang/test/Modules/Inputs/gmodules-deduction-guide.h`
Defines `A`, template `S(const A&)`, deduction guide `S(const A&) -> S<A>`, and `typedef decltype(S(A())) Type0;`. Role is deduction-guide serialization/import test.

## `sources/llvm-project/clang/test/Modules/Inputs/gmodules-preferred-name-alias.h`
Defines forward `Foo`, alias `Bar = Foo<T>`, then `[[clang::preferred_name(Bar<T>)]] Foo`, and `Baz` containing `Foo<char>`. Role is preferred-name debug/import test using alias templates.

## `sources/llvm-project/clang/test/Modules/Inputs/gmodules-preferred-name-typedef.h`
Like previous, but preferred name uses typedef `Bar = Foo<char>`. Role is preferred-name attribute with typedefs.

## `sources/llvm-project/clang/test/Modules/Inputs/gnumode-non-benign/module.h`
Errors if `linux` macro is defined, detecting accidental GNUMode=1. Role is module build-mode isolation fixture. Risk/study: absence of `linux` is the required outcome.

## `sources/llvm-project/clang/test/Modules/Inputs/header-attribs/bar.h`
Declares `extern int b;`; simple payload for header-attribute module-map tests.

## `sources/llvm-project/clang/test/Modules/Inputs/header-attribs/baz.h`
Declares `extern int c;`; sibling payload.

## `sources/llvm-project/clang/test/Modules/Inputs/header-attribs/foo.h`
Declares `extern int a;`; sibling payload.

## `sources/llvm-project/clang/test/Modules/Inputs/header-in-multiple-maps/a.h`
Defines `struct A {};`; header intentionally referenced by multiple module maps.

## `sources/llvm-project/clang/test/Modules/Inputs/hidden-names/hidden.h`
Defines `namespace NS { struct X {}; }`; hidden-name payload.

## `sources/llvm-project/clang/test/Modules/Inputs/hidden-names/visible.h`
Defines empty `namespace NS {}`; visible-name counterpart for merge/lookup tests.

## `sources/llvm-project/clang/test/Modules/Inputs/ignored_macros.h`
Defines `Point` and conditionally declares `has_ignored` under `IGNORED`. Role is ignored-macro configuration test. Risk/study: module cache should ignore the specified macro.

## `sources/llvm-project/clang/test/Modules/Inputs/implicit-built-Werror-using-W/convert.h`
Template `convert` plus optional diagnostic pragmas controlling `-Wshorten-64-to-32`. Role is interaction between imported warning state and caller `-W`/`-Werror`. Risk/study: pragma-configured warning severity is the feature.

## `sources/llvm-project/clang/test/Modules/Inputs/implicit-invalidate-chain/A.h`
Includes `B.h`; part of chained invalidation test.

## `sources/llvm-project/clang/test/Modules/Inputs/implicit-invalidate-chain/B.h`
Includes `C.h`; chain node.

## `sources/llvm-project/clang/test/Modules/Inputs/implicit-invalidate-chain/C.h`
Includes `D.h`; deeper chain node referenced in invalidation tests.

## `sources/llvm-project/clang/test/Modules/Inputs/implicit-invalidate-common/A.h`
Includes `Common.h`; one branch of common-dependency invalidation test.

## `sources/llvm-project/clang/test/Modules/Inputs/implicit-invalidate-common/B.h`
Includes `Common.h`; sibling branch.

## `sources/llvm-project/clang/test/Modules/Inputs/implicit-invalidate-common/Common.h`
Comment-only common header. Role is shared invalidation target.

## `sources/llvm-project/clang/test/Modules/Inputs/implicit-private-canonical/A.framework/Headers/a.h`
Declares `extern int APUBLIC;`; public header for canonical private-header name tests.

## `sources/llvm-project/clang/test/Modules/Inputs/implicit-private-canonical/A.framework/Headers/aprivate.h`
Declares `extern int APRIVATE;`; public-side copy of private header to test canonicalization.

## `sources/llvm-project/clang/test/Modules/Inputs/implicit-private-canonical/A.framework/PrivateHeaders/aprivate.h`
Same `APRIVATE` declaration under private path. Role is canonical public/private same-name mapping.

## `sources/llvm-project/clang/test/Modules/Inputs/implicit-private-with-different-name/A.framework/Headers/a.h`
Declares `APUBLIC`; public side for different-name private-header tests.

## `sources/llvm-project/clang/test/Modules/Inputs/implicit-private-with-different-name/A.framework/PrivateHeaders/aprivate.h`
Declares `APRIVATE`; private header only, different-name mapping case.

## `sources/llvm-project/clang/test/Modules/Inputs/implicit-private-with-submodule/A.framework/Headers/a.h`
Declares `APUBLIC`; public header for private-submodule tests.

## `sources/llvm-project/clang/test/Modules/Inputs/implicit-private-with-submodule/A.framework/Headers/aprivate.h`
Declares `APRIVATE`; public path copy to test submodule/private behavior.

## `sources/llvm-project/clang/test/Modules/Inputs/implicit-private-with-submodule/A.framework/PrivateHeaders/aprivate.h`
Declares `APRIVATE`; private path copy. Role is implicit private submodule mapping.

## `sources/llvm-project/clang/test/Modules/Inputs/implicit-private-without-public/DeprecatedModuleMapLocation.framework/PrivateHeaders/A.h`
Declares `void a(void);`; private-only framework header used when no public umbrella/modulemap exists.

## `sources/llvm-project/clang/test/Modules/Inputs/implicit-private-without-public/Foo.framework/PrivateHeaders/Foo_Priv.h`
Declares `void foo_private(void);`; another private-only framework payload.

## `sources/llvm-project/clang/test/Modules/Inputs/import-decl.h`
Defines `struct T {};`; minimal declaration-import fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/import-once/ImportOnce.framework/Headers/ImportOnce.h`
No guards on purpose; defines `enum SomeSimpleEnum`. Role is ensuring module import still behaves like import-once despite textual header lacking guards.

## `sources/llvm-project/clang/test/Modules/Inputs/import-once/IndirectImporter.framework/Headers/IndirectImporter.h`
Imports `<Unrelated/Unrelated.h>` and `<ImportOnce/ImportOnce.h>`; indirect-import fixture for prior header.

## `sources/llvm-project/clang/test/Modules/Inputs/import-once/Unrelated.framework/Headers/Unrelated.h`
Declares `void foo(void);`; unrelated framework leaf.

## `sources/llvm-project/clang/test/Modules/Inputs/import-textual/M/A/A.h`
Imports textual `"someheader.h"` and typedefs `myint aint;`; role is textual-header reimport across submodules with guards.

## `sources/llvm-project/clang/test/Modules/Inputs/import-textual/M/B/B.h`
Same pattern typedefing `bint`; companion submodule.

## `sources/llvm-project/clang/test/Modules/Inputs/import-textual/M/someheader.h`
Guarded `typedef int myint;`; shared textual header for previous pair. Risk/study: header guard prevents duplicate typedefs.

## `sources/llvm-project/clang/test/Modules/Inputs/import-textual/M2/A/A.h`
Like M/A but with unguarded shared header in sibling tree. Role is negative/alternate textual import behavior.

## `sources/llvm-project/clang/test/Modules/Inputs/import-textual/M2/B/B.h`
Typedefs `bint` via same unguarded textual header.

## `sources/llvm-project/clang/test/Modules/Inputs/import-textual/M2/someheader.h`
Unguarded `typedef int myint;`; used to test repeated textual import behavior without header guards.

## `sources/llvm-project/clang/test/Modules/Inputs/include-relative/a.h`
Declares `extern int n;`; simple relative-include payload.

## `sources/llvm-project/clang/test/Modules/Inputs/include_next/x/a.h`
`#include_next "a.h"` then `enum { ax = 1 };`; tests `include_next` with quotes and layered search paths.

## `sources/llvm-project/clang/test/Modules/Inputs/include_next/x/subdir/b.h`
`#include_next <b.h>` then `enum { bx = 3 };`; angle-bracket `include_next` sibling.

## `sources/llvm-project/clang/test/Modules/Inputs/include_next/y/a.h`
Defines `enum { ay = 2 };`; downstream target of `include_next`.

## `sources/llvm-project/clang/test/Modules/Inputs/include_next/y/b.h`
Defines `enum { by = 4 };`; downstream target of `include_next`.

## `sources/llvm-project/clang/test/Modules/Inputs/incomplete-framework-module/Foo.framework/Headers/Foo.h`
Comment-only public header for incomplete-framework-module tests.

## `sources/llvm-project/clang/test/Modules/Inputs/incomplete-framework-module/Foo.framework/Headers/FooB.h`
Comment-only second public header; used when umbrella is incomplete.

## `sources/llvm-project/clang/test/Modules/Inputs/incomplete-umbrella/Foo.framework/Headers/Bar.h`
Defines `BAR_PUBLIC 1`; public header omitted/present under incomplete umbrella tests.

## `sources/llvm-project/clang/test/Modules/Inputs/incomplete-umbrella/Foo.framework/Headers/FooPublic.h`
Comment-only public umbrella variant.

## `sources/llvm-project/clang/test/Modules/Inputs/incomplete-umbrella/Foo.framework/PrivateHeaders/Baz.h`
Defines `BAZ_PRIVATE 1`; private header for incomplete umbrella coverage.

## `sources/llvm-project/clang/test/Modules/Inputs/incomplete-umbrella/Foo.framework/PrivateHeaders/Foo.h`
Comment-only private umbrella header. Role is private/public split when umbrella is incomplete.

## `sources/llvm-project/clang/test/Modules/Inputs/incomplete_mod.h`
Includes missing header `incomplete_mod_missing.h`; top of incomplete-module test. Risk/study: should surface missing/incomplete imported symbol behavior.

## `sources/llvm-project/clang/test/Modules/Inputs/incomplete_mod_missing.h`
Declares `extern int *missing;`; missing-definition payload for previous header.

## `sources/llvm-project/clang/test/Modules/Inputs/inferred-attr/InferredExternC.framework/Headers/InferredExternC.h`
Comment-only framework header. Used where inferred module attributes like `extern_c` are tested.

## `sources/llvm-project/clang/test/Modules/Inputs/inherit-attribute/a.h`
Guarded class `Foo` with member `step` and ctor; baseline for attribute inheritance across redeclarations. Risk/study: simple class keeps focus on attributes.

## `sources/llvm-project/clang/test/Modules/Inputs/inherit-attribute/b.h`
Includes `a.h` and takes address `&Foo::step;`; consumer forcing member reference lookup.

## `sources/llvm-project/clang/test/Modules/Inputs/inherit-attribute/c.h`
Includes `a.h`; control/extra import node.

## `sources/llvm-project/clang/test/Modules/Inputs/initializer_list/direct.h`
Defines tiny `std::initializer_list` and `std::min(initializer_list<T>)`; used for initializer-list import tests. Risk/study: simplified standard-library model.

## `sources/llvm-project/clang/test/Modules/Inputs/initializer_list/indirect.h`
Includes `direct.h`; wrapper used for transitive initializer_list visibility.

## `sources/llvm-project/clang/test/Modules/Inputs/innerstructredef.h`
Defines `Outer` with inline-defined `Inner` and member `field`; comment notes definition may be hidden under submodule visibility. Role is hidden-inner-struct redeclaration fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/interface-diagnose-missing-import/Foo.framework/Headers/Bar.h`
Comment-only public header. Role is innocuous sibling when public umbrella reaches private header.

## `sources/llvm-project/clang/test/Modules/Inputs/interface-diagnose-missing-import/Foo.framework/Headers/Foo.h`
Imports private `<Foo/RandoPriv.h>` and public `<Foo/Bar.h>`; intentional public-to-private include to test missing-import diagnostics.

## `sources/llvm-project/clang/test/Modules/Inputs/interface-diagnose-missing-import/Foo.framework/PrivateHeaders/RandoPriv.h`
Defines `NSObject` and subclass `Buggy`; private ObjC payload that should not leak through public interface.

## `sources/llvm-project/clang/test/Modules/Inputs/internal-constants/a.h`
Pragma-once include of `const.h` and inline `f()` returning `N::k`; one branch of internal-constant linkage test.

## `sources/llvm-project/clang/test/Modules/Inputs/internal-constants/b.h`
Pragma-once include of `const.h` and inline `g()` returning `N::k`; sibling branch.

## `sources/llvm-project/clang/test/Modules/Inputs/internal-constants/c.h`
Pragma-once include of `a.h` and inline `h()` returning `N::k`; transitive branch. Risk/study: internal `const` linkage across modules.

## `sources/llvm-project/clang/test/Modules/Inputs/internal-constants/const.h`
Defines `namespace N { const int k = 5; }`; payload for internal-linkage constant tests.

## `sources/llvm-project/clang/test/Modules/Inputs/invalid-module-id/NC.framework/Headers/NC.h`
Imports `<NC/NUGeometry.h>`; top of invalid-module-id path involving header names with hyphens.

## `sources/llvm-project/clang/test/Modules/Inputs/invalid-module-id/NC.framework/Headers/NU-Visibility.h`
Comment-only header with hyphenated name; used to test invalid module identifier handling.

## `sources/llvm-project/clang/test/Modules/Inputs/invalid-module-id/NC.framework/Headers/NUGeometry.h`
Imports `<NC/NU-Visibility.h>`; path that should challenge module-id derivation.

## `sources/llvm-project/clang/test/Modules/Inputs/invalid-module-id/NC.framework/PrivateHeaders/NUAssert.h`
Imports `<NC/NULog.h>`; private chain in same invalid-id suite.

## `sources/llvm-project/clang/test/Modules/Inputs/invalid-module-id/NC.framework/PrivateHeaders/NULog.h`
Imports `<NC/NU-Visibility.h>`; private/public interaction with hyphenated header names.

## `sources/llvm-project/clang/test/Modules/Inputs/invalidate-identifiers/a.h`
Macro cascade `DEPTH_0`..`DEPTH_B` generates many typedef identifiers from `i`, then declares `extern i v;`. Role is forcing identifier-table reallocation during module load. Risk/study: explosion of identifiers is intentional.

## `sources/llvm-project/clang/test/Modules/Inputs/invalidate-identifiers/b.h`
Declares `extern int v;` then includes `a.h`; consumer for identifier invalidation regression.

## `sources/llvm-project/clang/test/Modules/Inputs/irgen.h`
Defines `static inline int triple(int x) { return x * 3; }`; tiny IR generation payload.

## `sources/llvm-project/clang/test/Modules/Inputs/libc-libcxx/include/c++/math.h`
`#include_next <math.h>` then template `abs`; fake libc++ overlay header. Role is stdlib/libc header layering test.

## `sources/llvm-project/clang/test/Modules/Inputs/libc-libcxx/include/c++/stdlib.h`
`#include_next "stdlib.h"`; wrapper header in same overlay test.

## `sources/llvm-project/clang/test/Modules/Inputs/libc-libcxx/include/math.h`
Declares `int abs(int);`; fake libc `math.h` payload.

## `sources/llvm-project/clang/test/Modules/Inputs/libc-libcxx/include/stdlib.h`
Includes `<math.h>`; fake libc layering source.

## `sources/llvm-project/clang/test/Modules/Inputs/libc-libcxx/sysroot/Frameworks/A.framework/Headers/A.h`
Header mixing framework include `<A/int.h>` and `<stdint.h>`, then typedefing `my_a` within `extern "C"`. Role is sysroot framework + libcxx layering test. Risk/study: brace placement is intentionally odd/simplified.

## `sources/llvm-project/clang/test/Modules/Inputs/libc-libcxx/sysroot/Frameworks/A.framework/Headers/int.h`
Similar to previous, typedefing `myint` from `int_fast32_t`. Role is framework internal header layering.

## `sources/llvm-project/clang/test/Modules/Inputs/libc-libcxx/sysroot/usr/include/c++/v1/math.h`
Fake libc++ `math.h` wrapping system `math.h`, adding template `abs`, then including `<type_traits>`. Role is more realistic sysroot overlay test.

## `sources/llvm-project/clang/test/Modules/Inputs/libc-libcxx/sysroot/usr/include/c++/v1/stddef.h`
Fake libc++ `stddef.h` including `<__config>` and `#include_next <stddef.h>`. Role is sysroot modular stddef layering.

## `sources/llvm-project/clang/test/Modules/Inputs/libc-libcxx/sysroot/usr/include/c++/v1/stdint.h`
Fake libc++ `stdint.h` with `#include_next "stdint.h"`; layering fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/libc-libcxx/sysroot/usr/include/c++/v1/stdio.h`
Fake libc++ `stdio.h` including `<__config>` only; presence-layering test.

## `sources/llvm-project/clang/test/Modules/Inputs/libc-libcxx/sysroot/usr/include/c++/v1/stdlib.h`
Fake libc++ `stdlib.h` doing `#include_next "stdlib.h"`; wrapper fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/libc-libcxx/sysroot/usr/include/math.h`
Declares `int abs(int);`; sysroot libc leaf.

## `sources/llvm-project/clang/test/Modules/Inputs/libc-libcxx/sysroot/usr/include/stddef.h`
Guarded fake stddef including `"sys/_types/_ptrdiff_t.h"`. Role is modular standard header decomposition.

## `sources/llvm-project/clang/test/Modules/Inputs/libc-libcxx/sysroot/usr/include/stdint.h`
Defines many integer typedefs, though `intptr_t/uintptr_t` are pointer types here. Role is sysroot integer-type payload. Risk/study: simplified, nonstandard definitions are deliberate.

## `sources/llvm-project/clang/test/Modules/Inputs/libc-libcxx/sysroot/usr/include/stdio.h`
Guarded empty-ish `DARWIN_STDIO_H`; placeholder system header.

## `sources/llvm-project/clang/test/Modules/Inputs/libc-libcxx/sysroot/usr/include/stdlib.h`
Includes `<math.h>`; fake stdlib layering target.

## `sources/llvm-project/clang/test/Modules/Inputs/libc-libcxx/sysroot/usr/include/sys/_types/_ptrdiff_t.h`
Guarded typedef `ptrdiff_t`; low-level system type fragment.

## `sources/llvm-project/clang/test/Modules/Inputs/libc-libcxx/sysroot/usr/include/sys/_types/_types.h`
Umbrella including `_ptrdiff_t.h`; low-level system umbrella fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/libc-libcxx/sysroot/usr/include/util.h`
Guarded header including `<stdio.h>`; extra system utility header in sysroot tests.

## `sources/llvm-project/clang/test/Modules/Inputs/libstdcxx-ambiguous-internal/a.h`
Guarded `static inline void f(){}` and `constexpr int n = 0;`; base for ambiguous internal linkage tests. Risk/study: internal linkage across imports.

## `sources/llvm-project/clang/test/Modules/Inputs/libstdcxx-ambiguous-internal/b.h`
Includes `a.h`; one wrapper path.

## `sources/llvm-project/clang/test/Modules/Inputs/libstdcxx-ambiguous-internal/c.h`
Includes `a.h`; second wrapper path.

## `sources/llvm-project/clang/test/Modules/Inputs/libstdcxx-ambiguous-internal/d.h`
Includes `b.h` and `c.h`, defines inline `g()` calling `f()` and `h()` returning `n`. Role is exposing ambiguity if internal entities fail to merge.

## `sources/llvm-project/clang/test/Modules/Inputs/linkage-merge-bar.h`
Includes `<linkage-merge-foo.h>` and `using ::g;`; tests linkage/using-decl merge of static function names.

## `sources/llvm-project/clang/test/Modules/Inputs/linkage-merge-foo.h`
Declares extern `f()` and static `g(int)`; payload for linkage merge tests.

## `sources/llvm-project/clang/test/Modules/Inputs/linkage-merge-sub.h`
Declares extern/static functions and vars `f0..f3`, `v0..v3`, plus `typedef int T0;`; rich linkage-classification fixture. Risk/study: internal/external linkage mix is the point.

## `sources/llvm-project/clang/test/Modules/Inputs/load_failure.h`
Declares `int fail(int);`; small symbol used in load-failure regression tests.

## `sources/llvm-project/clang/test/Modules/Inputs/lookup-assert-protocol/Base.h`
Defines ObjC protocol `BaseProtocol -test;`; base for protocol lookup assertions.

## `sources/llvm-project/clang/test/Modules/Inputs/lookup-assert-protocol/Derive.h`
Includes `Base.h` and defines `DerivedProtocol<BaseProtocol> -test2;`; protocol inheritance fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/lookup-assert-protocol/H3.h`
Includes `Base.h`; wrapper/control for same suite.

## `sources/llvm-project/clang/test/Modules/Inputs/lookup-assert/Base.h`
Defines interface `BaseInterface -test;`; class lookup assertion base.

## `sources/llvm-project/clang/test/Modules/Inputs/lookup-assert/Derive.h`
Includes `Base.h` and defines subclass `DerivedInterface`; simple inheritance fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/lookup-assert/H3.h`
Includes `Base.h`; wrapper/control header.

## `sources/llvm-project/clang/test/Modules/Inputs/lookup_left.h`
Defines ObjC interface `A -method`; left-side selector lookup fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/lookup_left.hpp`
Declares `int *f0(int*)` and `#pragma weak weak_identifier` expecting warning; C++ lookup/weak-identifier fixture. Risk/study: warning is intentional.

## `sources/llvm-project/clang/test/Modules/Inputs/lookup_right.h`
Defines ObjC interface `B -method` returning `double`; right-side selector lookup counterpart.

## `sources/llvm-project/clang/test/Modules/Inputs/lookup_right.hpp`
Declares `float *f0(float*);`; C++ overload counterpart to left side.

## `sources/llvm-project/clang/test/Modules/Inputs/lsv-debuginfo/A/ADT.h`
Template-heavy `llvm`-like storage types `AlignedCharArray`, `SmallVector`, `Optional`; debug-info/local-submodule-visibility fixture. Risk/study: nested templates and inline namespace option via `WITH_NAMESPACE` drive type naming.

## `sources/llvm-project/clang/test/Modules/Inputs/lsv-debuginfo/B/B.h`
Includes `A/ADT.h` and `C/C.h`, defines `llvm::S` and class `C` containing `Optional<S>`. Role is debug-info type nesting across modules.

## `sources/llvm-project/clang/test/Modules/Inputs/lsv-debuginfo/C/C.h`
Includes `A/ADT.h`, defines `llvm::D::Q` and `SmallVector<Q,4> q;`. Role is nested private type debug-info coverage.

## `sources/llvm-project/clang/test/Modules/Inputs/lsv-private-macro/mod.map`
Module map declaring `self` and `other` over `self.h`/`other.h`. Role is local-submodule-visibility private/public macro propagation fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/lsv-private-macro/other.h`
Defines `OTHER_PRIVATE`, `OTHER_PUBLIC`, `OTHER_DEFAULT` with private/public macro markers. Role is macro visibility classification.

## `sources/llvm-project/clang/test/Modules/Inputs/lsv-private-macro/self.h`
Defines `SELF_PRIVATE`, `SELF_PUBLIC`, `SELF_DEFAULT` similarly. Companion macro visibility fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/macro-ambiguity/a/quote/a_quote.h`
Defines quote-header macros `FOO1_QUOTE/BAR1_QUOTE/BAZ1_QUOTE`; one source of ambiguous macro definitions.

## `sources/llvm-project/clang/test/Modules/Inputs/macro-ambiguity/a/system/a_system.h`
Same pattern for system-header macros, preceded by `#pragma GCC system_header`. Role is ambiguity resolution differing by system-ness.

## `sources/llvm-project/clang/test/Modules/Inputs/macro-ambiguity/b/quote/b_quote.h`
Defines `FOO2/BAR2/BAZ2_QUOTE`; second quote-header source.

## `sources/llvm-project/clang/test/Modules/Inputs/macro-ambiguity/b/system/b_system.h`
System-header counterpart to `b_quote.h`. Risk/study: systemness affects ambiguity diagnostics.

## `sources/llvm-project/clang/test/Modules/Inputs/macro-ambiguity/c/quote/c_quote.h`
Redefines `FOO1_QUOTE` and `FOO2_QUOTE` as `2 * x`; conflict source for quote headers.

## `sources/llvm-project/clang/test/Modules/Inputs/macro-ambiguity/c/system/c_system.h`
System-header conflict source for `FOO1/FOO2_SYSTEM`.

## `sources/llvm-project/clang/test/Modules/Inputs/macro-ambiguity/d/quote/d_quote.h`
Redefines `BAR1_QUOTE` and `BAR2_QUOTE`; quote conflict source.

## `sources/llvm-project/clang/test/Modules/Inputs/macro-ambiguity/d/system/d_system.h`
System-header counterpart for `BAR1/2_SYSTEM`.

## `sources/llvm-project/clang/test/Modules/Inputs/macro-ambiguity/e/quote/e_quote.h`
Redefines `BAZ1_QUOTE` and `BAZ2_QUOTE`; quote conflict source.

## `sources/llvm-project/clang/test/Modules/Inputs/macro-ambiguity/e/system/e_system.h`
System-header counterpart for `BAZ1/2_SYSTEM`.

## `sources/llvm-project/clang/test/Modules/Inputs/macro-hiding/a1.h`
Defines `assert(x)`; one source in macro-hiding tests.

## `sources/llvm-project/clang/test/Modules/Inputs/macro-hiding/a2.h`
Empty header; control in hiding chain.

## `sources/llvm-project/clang/test/Modules/Inputs/macro-hiding/b1.h`
Empty sibling control.

## `sources/llvm-project/clang/test/Modules/Inputs/macro-hiding/b2.h`
Includes `a2.h` then defines `assert(x)`; layered macro definition source.

## `sources/llvm-project/clang/test/Modules/Inputs/macro-hiding/c1.h`
Includes `b1.h` then defines `assert(x)`; another layered source.

## `sources/llvm-project/clang/test/Modules/Inputs/macro-hiding/d1.h`
Includes `a2.h` then defines `assert(x)`; similar source for hiding tests.

## `sources/llvm-project/clang/test/Modules/Inputs/macro-hiding/e1.h`
Includes `a1.h`; imported macro source wrapper.

## `sources/llvm-project/clang/test/Modules/Inputs/macro-hiding/e2.h`
Includes `a1.h` and inline `e1()` calling `assert(true);`; proves macro expansion after import.

## `sources/llvm-project/clang/test/Modules/Inputs/macro-masking/a.h`
Defines `MACRO` then includes `b.h`; masking/undef propagation fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/macro-masking/b.h`
`#undef MACRO`; companion to previous.

## `sources/llvm-project/clang/test/Modules/Inputs/macro-reexport/a1.h`
Defines `assert(x) a`; one macro-reexport origin.

## `sources/llvm-project/clang/test/Modules/Inputs/macro-reexport/a2.h`
Empty control header.

## `sources/llvm-project/clang/test/Modules/Inputs/macro-reexport/b1.h`
Empty control sibling.

## `sources/llvm-project/clang/test/Modules/Inputs/macro-reexport/b2.h`
Includes `a2.h` then defines `assert(x) b`; second origin.

## `sources/llvm-project/clang/test/Modules/Inputs/macro-reexport/c1.h`
Pragma-once, includes `b1.h`, defines `assert(x) c`; third origin with header guard.

## `sources/llvm-project/clang/test/Modules/Inputs/macro-reexport/d1.h`
Pragma-once, includes `c1.h`, undefines and redefines `assert(x) d`; reexport override source.

## `sources/llvm-project/clang/test/Modules/Inputs/macro-reexport/d2.h`
Includes `b2.h`; wrapper path for second origin.

## `sources/llvm-project/clang/test/Modules/Inputs/macro-reexport/e1.h`
Includes `c1.h` then undefines `assert`; test of macro removal through reexport.

## `sources/llvm-project/clang/test/Modules/Inputs/macro-reexport/e2.h`
Includes `d1.h` then undefines `assert`; second undef path.

## `sources/llvm-project/clang/test/Modules/Inputs/macro-reexport/f1.h`
Includes `e1.h` and `d1.h`; combined import path to test final macro visibility.

## `sources/llvm-project/clang/test/Modules/Inputs/macro-undef-through-pch/A.h`
Defines then undefines `AB`; PCH/module macro-undef propagation fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/macro-undef-through-pch/foo.h`
`@import A;`; consumer ensuring undef survives through PCH/module import.

## `sources/llvm-project/clang/test/Modules/Inputs/macros-indirect.h`
Defines `INDIRECTLY_IN_MACROS 1`; secondary macro imported via `macros.h`.

## `sources/llvm-project/clang/test/Modules/Inputs/macros.h`
Defines/exports/private-marks macros `MODULE`, `INTEGER`, `FLOAT`, checks `__building_module(macros)`, includes `macros-indirect.h`, and declares `int (INTEGER);`. Role is central macro import/export visibility fixture. Risk/study: `#__public_macro`/`#__private_macro` behavior is the subject.

## `sources/llvm-project/clang/test/Modules/Inputs/macros_bottom.h`
Imports `macros_right` and declares `TOP_DEF_RIGHT_UNDEF *TDRUp;`; consumer that depends on macro state from above modules.

## `sources/llvm-project/clang/test/Modules/Inputs/macros_left.h`
Imports `macros_top`, defines/undefines several `LEFT_*` and `FN_ADD`; left-side macro state contributor. Risk/study: deliberate identical/different definitions for conflict resolution tests.

## `sources/llvm-project/clang/test/Modules/Inputs/macros_other.h`
Undefines/defines `TOP_OTHER_*`; third macro-state contributor. Role is redefinition/undef ordering.

## `sources/llvm-project/clang/test/Modules/Inputs/macros_right.h`
Imports `macros_top`, defines `RIGHT`, redefines `LEFT_RIGHT_*`, `TOP_RIGHT_REDEF`, `FN_ADD`, and undefines `TOP_OTHER_DEF_RIGHT_UNDEF`. Role is right-side contributor in macro merge tests.

## `sources/llvm-project/clang/test/Modules/Inputs/macros_right_undef.h`
Undefines `TOP_RIGHT_UNDEF`, imports `macros_top`, then undefines other top macros. Role is undef-propagation fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/macros_top.h`
Defines many `TOP_*` macros, performs redefinitions/undefs, and sets base state for left/right/other submodules. Role is root macro-state module. Risk/study: exact define/undef ordering is semantically important.

## `sources/llvm-project/clang/test/Modules/Inputs/macros_top_b.h`
Includes `macros_top.h`, then repeatedly redefines `TOP_REDEF_IN_SUBMODULES`. Role is testing macro redefinition across reexports.

## `sources/llvm-project/clang/test/Modules/Inputs/macros_top_c.h`
Includes `macros_top_b.h` then undefines `TOP_REDEF_IN_SUBMODULES`; final state test.

## `sources/llvm-project/clang/test/Modules/Inputs/malformed-overload/X.h`
Declares ObjC `NSLog` with `format(__NSString__)` and `not_tail_called`; fixture for malformed-overload diagnostics in imported headers.

## `sources/llvm-project/clang/test/Modules/Inputs/malformed/a1.h`
Starts `void f() {` without closing; intentionally malformed header. Role is parser recovery through modular imports.

## `sources/llvm-project/clang/test/Modules/Inputs/malformed/a2.h`
Just `}`; paired with `a1.h` to test split malformed constructs across headers.

## `sources/llvm-project/clang/test/Modules/Inputs/malformed/b1.h`
Defines `struct S` and includes `"b2.h"` inside it; used to test recovery from header inclusion in class scope.

## `sources/llvm-project/clang/test/Modules/Inputs/malformed/b2.h`
Defines `void g() {}`; when included into `struct S`, becomes malformed member syntax intentionally.

## `sources/llvm-project/clang/test/Modules/Inputs/malformed/c.h`
Template `f()` referencing `T::error`; dependent invalid expression fixture. Risk/study: should not diagnose until instantiated.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-anon-in-template/a.h`
Defines `is_floating<T>` with anonymous enum `value` and typedef `type`; base for anonymous-in-template merge regression.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-anon-in-template/b.h`
Includes `a.h` and sets `bool k = is_floating<int>::value;`; consumer instantiating the anonymous enum member.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-anon-in-template/c.h`
Redefines same template, includes `b.h`, and uses `value` again. Role is duplicate template definition merge with anonymous enum member.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-class-definition-visibility/a.h`
Defines `struct A {};`; payload for class-definition visibility tests.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-class-definition-visibility/b.h`
Includes `a.h` and defines `struct B {};`; same-module definition visibility baseline.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-class-definition-visibility/c.h`
Forward declares `struct A;`; module that sees only decl, not def.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-class-definition-visibility/d.h`
Defines `struct B {};`; sibling visible definition.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-class-definition-visibility/e.h`
Includes `a.h` and defines `struct B {};`; another variant ensuring definition visibility across module composition.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-decl-context/a.h`
Rich decl-context fixture: template `A` with many ctors, function template `fff`, inline `ff`, `Aggregate`, and deleted `operator==`. Role is ensuring merged templates/ctors preserve decl context and overload sets.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-decl-context/b.h`
Includes `a.h`; wrapper node.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-decl-context/c.h`
Includes `a.h` and `b.h`; aggregation path.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-decl-context/d.h`
Same includes as `c.h`; alternate aggregation path for merge tests.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-decl-order/a.h`
Defines `N::SA` befriending `foo`, then `foo` declaration. Role is friend/decl-order merge regression.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-decl-order/b.h`
Defines `N::SB` befriending `foo`, then includes `a.h`; variant ordering fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-dependent-friends/a.h`
Template `N::A` with friend `f(A)` and global `a = f(N::A<int>());`; dependent friend instantiation fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-dependent-friends/b.h`
Same pattern with global `b`; second source.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-dependent-friends/c.h`
Same pattern with global `e`, then includes `a.h` and `b.h`; aggregation that should merge friend functions.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-dependent-friends/d.h`
Defines template `A` then includes `c.h`; further merge-order variation.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-fn-prototype-tags/a.h`
Includes `c.h` then declares `void ftw(struct stat);`; function-prototype tag lookup fixture with full definition available.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-fn-prototype-tags/b.h`
Forward declares `struct stat;`; alternate tag provenance.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-fn-prototype-tags/c.h`
Guarded definition `struct stat {};`; concrete tag definition.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-friends/decl.h`
Declares `namespace N { struct foo; }`; base friend target.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-friends/friend.h`
Defines `N::n8` befriending `foo`, then includes `decl.h`; friend merge regression.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-function-defs/a.h`
Defines polymorphic `X` and inline `X::f()`. Role is function definition merge/codegen visibility fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-function-defs/b.h`
Empty companion header. Presence control.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-implicit-special-members/a.h`
Defines `pthread_mutex_t` with `int lock;`; one source for duplicate implicit special member tests.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-implicit-special-members/b.h`
Same `pthread_mutex_t` definition; second source to merge.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-implicit-special-members/c.h`
Includes both headers and reads `pthread_mutex_t().lock`; consumer forcing temporary construction on merged type.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-lifetime-extended-temporary/a.h`
Defines `constexpr const int& LETemp = 0;`; base for lifetime-extended temporary merge tests.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-lifetime-extended-temporary/b.h`
Includes `a.h` and defines `constexpr const int* PtrTemp1 = &LETemp;`; first consumer.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-lifetime-extended-temporary/c.h`
Includes `a.h` and defines `PtrTemp2`; second consumer verifying shared temporary identity.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-name-for-linkage/a.h`
Typedefs anonymous union `pthread_mutex_t`; name-for-linkage merge fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-name-for-linkage/b.h`
Typedefs same anonymous union, defines `merged_after_definition`, then includes `c1.h`; variant where definition precedes merge.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-name-for-linkage/c1.h`
Comment-only placeholder; path participant.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-name-for-linkage/c2.h`
Defines `merged_after_definition`; alternate same-name definition source.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-nested-templates/a.h`
Includes `string.ii`; top of nested-template merge regression.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-nested-templates/b.h`
Includes `a.h` and uses `std::wstring::iterator j;`; consumer of nested template member type.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-nested-templates/c.h`
Includes `string.ii`, uses `std::wstring::iterator i;`, then includes `b.h`; repeated nested-template definition merge path.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-record-definition/RecordDef.framework/Headers/RecordDef.h`
Defines `Buffer`, `AnonymousStruct` with anonymous inner struct, and bitfield union `UnionRecord` after typedefs. Role is record-definition merge fixture with typedef-before-definition ordering.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-record-definition/RecordDefCopy.framework/Headers/RecordDefCopy.h`
Byte-for-byte copy of `RecordDef.h`; companion for cross-module identical-record merge.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-record-definition/RecordDefHidden.framework/Headers/Hidden.h`
Same record definitions under “hidden” module header; used when one module hides the record. Risk/study: visibility rather than structure differs.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-record-definition/RecordDefHidden.framework/Headers/Visible.h`
Empty header creating the module around `Hidden.h`; role is visibility boundary.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-record-definition/RecordDefIncluder.framework/Headers/RecordDefIncluder.h`
Imports `<RecordDef/RecordDef.h>`; inclusion wrapper for record-definition merge tests.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-target-features/foo.h`
Guarded definition `int foo(int x) { return x + 42; }`; payload for target-feature merge/codegen tests.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-template-friend/def.h`
Defines `ns::C<T>`; target of friend template declaration in companion header.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-template-friend/friend.h`
Forward declares `ns::C`, then class `A` befriends `::ns::C<T>`. Role is template-friend merge/lookup regression.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-template-members/a1.h`
Defines template `N::A` with ctor and typedef `AI = A<int>`; one source for template-member merging.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-template-members/a2.h`
Same as `a1.h`; second source.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-template-members/b1.h`
Includes `a1.h` and defines global `N::A<int> b1;`; forces update record for definition/ctors.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-template-members/b2.h`
Same with `a2.h` and global `b2;`; second update record source.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-template-members/c.h`
Defines template `N::A`, instantiates it in member `C::a`, then includes `b1.h`; role is ordering-sensitive update/instantiation merge regression.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-template-members/def.h`
Defines templates `A` and `B` where `B<int>::C` is `A<void>`; base for update-record merge tests.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-template-members/merge.h`
Includes `b1.h` and `b2.h`; aggregation path.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-template-members/update.h`
Includes `def.h` and instantiates `B<int>::C use1;`; forces template member update record.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-template-pattern-visibility/a.h`
Defines templates `A`, `B : A<T>`, and `C(T)`; baseline for template-pattern visibility tests.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-template-pattern-visibility/b.h`
Repeats same templates, instantiates `B<int>` and `C(0)`, and defines similar set inside `CrossModuleMerge`. Role is visibility after use/instantiation.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-template-pattern-visibility/c.h`
Defines same `CrossModuleMerge` templates alone; third module participant.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-template-pattern-visibility/d.h`
Empty header; control.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-template-specializations/a.h`
Defines `SmallString<unsigned>` primary and variable template `var_template`. Base for specialization merge tests.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-template-specializations/b.h`
Includes `a.h`, declares `f(SmallString<256>&)`, and template `use_var_template`. Role is one specialization consumer.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-template-specializations/c.h`
Includes `a.h`, defines `X` with `SmallString<256>`, forward-declares `use_var_template`, then includes `b.h`; repeated specialization visibility path.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-typedefs/a1.h`
Declares LLVM-like forward types and `MachineDomTreeNode`, plus `foo_t/foo2_t`. Role is typedef merge baseline.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-typedefs/a2.h`
Empty guarded header; included to vary merge path.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-typedefs/b1.h`
Defines same `foo_t/foo2_t`, includes `a2.h`, then same LLVM typedefs. Role is alternate declaration order for typedef merge.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-typedefs/b2.h`
Empty guarded header; control.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-using-decls/a.h`
Defines structs `X`, `YA`, `Z` and templates `C/D/E/F` with various `using` declarations; force-instantiates several. Role is using-declaration merge baseline, including C++17 pack `using T::f...`. Risk/study: using-kind/typename distinctions matter.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-using-decls/b.h`
Defines similar structures but with mismatched `using` forms in `D/E/F` and different helper types `YB/YBRev`. Role is negative/variant merge of using declarations. Risk/study: differences are intentionally subtle.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-var-template-def/a.h`
Guarded class template `S<T,v>` with static constexpr member definition. Base for variable-template definition merge.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-var-template-def/b1.h`
Re-declares/defines same template and member, then includes `a.h`; variant ordering fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-var-template-def/b2.h`
Standalone second definition of same template/member. Role is duplicate variable-template definition source.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-vtable-codegen/a.h`
Declares `struct A { virtual void x(); };`; base for vtable offset/codegen merge tests.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-vtable-codegen/b.h`
Includes `a.h`, defines `class B : virtual public A`, function `b(A*)` calling `p->x()` and instantiating `B`. Role is forcing vtable offset computation.

## `sources/llvm-project/clang/test/Modules/Inputs/merge-vtable-codegen/c.h`
Includes `a.h`; simple import path control.

## `sources/llvm-project/clang/test/Modules/Inputs/misplaced/misplaced-a.h`
Includes `misplaced-b.h` inside `namespace A::B`, expecting error that module import appears within namespace. Role is misplaced-import diagnostic fixture. Risk/study: namespace nesting is intentional.

## `sources/llvm-project/clang/test/Modules/Inputs/misplaced/misplaced-b.h`
Defines `int a;`; trivial payload for misplaced-import test.

## `sources/llvm-project/clang/test/Modules/Inputs/missing-header-local-visibility/a.h`
Includes `x.h` and declares `X a();`; one local-visibility branch.

## `sources/llvm-project/clang/test/Modules/Inputs/missing-header-local-visibility/all.h`
Includes `a.h` and `b.h`; aggregator to test both branches together.

## `sources/llvm-project/clang/test/Modules/Inputs/missing-header-local-visibility/b.h`
Includes `a.h` and declares `X b();`; sibling branch.

## `sources/llvm-project/clang/test/Modules/Inputs/missing-header-local-visibility/x.h`
Guarded `struct X {};`; shared payload type for previous headers.

## `sources/llvm-project/clang/test/Modules/Inputs/modular_maps-moduleb-cwd.map`
Defines module `B` with header/private header paths relative to cwd. Role is external module-map path resolution fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/modular_maps/a.h`
Guarded `const int a = 2;`; payload for modular map examples.

## `sources/llvm-project/clang/test/Modules/Inputs/modular_maps/b.h`
Guarded `const int b = 3;`; private-header payload.

## `sources/llvm-project/clang/test/Modules/Inputs/modular_maps/c.h`
Guarded `const int c = 5;`; third module payload.

## `sources/llvm-project/clang/test/Modules/Inputs/modular_maps/common.h`
Guarded `const int x = 2;`; common shared header across modular maps.

## `sources/llvm-project/clang/test/Modules/Inputs/modular_maps/modulea-cwd.map`
Defines module `A` with cwd-relative headers and extern module `B` map. Role is cwd path resolution test.

## `sources/llvm-project/clang/test/Modules/Inputs/modular_maps/modulea.map`
Defines module `A` with relative headers and extern module `B "moduleb.map"`. Role is normal relative module-map resolution.

## `sources/llvm-project/clang/test/Modules/Inputs/modular_maps/moduleb.map`
Defines module `B` with `common.h` and private `b.h`; used by `modulea.map`.

## `sources/llvm-project/clang/test/Modules/Inputs/modular_maps/modulec-cwd.map`
Defines module `C` with cwd-relative `c.h`; companion path-resolution fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/modular_maps/modulec.map`
Defines module `C` with relative `c.h`; normal counterpart.

## `sources/llvm-project/clang/test/Modules/Inputs/module-impl-with-link/foo.h`
Comment-only empty header. Role is placeholder for module implementation/link tests.

## `sources/llvm-project/clang/test/Modules/Inputs/module-map-path-hash/a.h`
Pragma-once `int a = 42;`; payload for module-map path hashing tests. Risk/study: actual content is trivial; path identity matters.

## `sources/llvm-project/clang/test/Modules/Inputs/module-name-used-by-objc-bridge/Interface.h`
Defines ObjC `@interface Interface`; target of `objc_bridge` attribute in next header.

## `sources/llvm-project/clang/test/Modules/Inputs/module-name-used-by-objc-bridge/InterfaceBridge.h`
Typedefs `Foo *Bar` with `__attribute__((objc_bridge(Interface)))`; role is ensuring module name use doesn’t conflict with ObjC bridge type resolution.

## `sources/llvm-project/clang/test/Modules/Inputs/module_private_left.h`
Declares/defines many `__module_private__` entities: `HiddenStruct`, overloaded templates `f1`, private class template `vector`, typedef `Integer`, and `vec_float`. Role is module-private visibility/merging fixture. Risk/study: duplicate private decls are intentional.

## `sources/llvm-project/clang/test/Modules/Inputs/module_private_right.h`
Defines `__module_private__` overloads of `f0`, private var `hidden_var`, inline `test_f0_in_right`, and `VisibleStruct` with private field/method. Role is right-side module-private visibility test.

## `sources/llvm-project/clang/test/Modules/Inputs/modulemaps-nomodules/header.h`
Empty header for no-modules/modulemap parsing tests.

## `sources/llvm-project/clang/test/Modules/Inputs/modules-with-same-name/DependsOnA/DependsOnA.h`
`@import A;`; used when multiple search paths contain modules named `A`. Role is ambiguity/resolution fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/modules-with-same-name/path1/A/a.h`
Defines `FROM_PATH 1`; first competing `A` module payload.

## `sources/llvm-project/clang/test/Modules/Inputs/modules-with-same-name/path2/A/a.h`
Defines `FROM_PATH 2`; second competing `A` module payload.

## `sources/llvm-project/clang/test/Modules/Inputs/ms-enums/A.h`
Forward declares `enum fwd_enum;`; MS enum extension visibility fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/ms-enums/B.h`
Includes `A.h`; wrapper for previous forward enum.

## `sources/llvm-project/clang/test/Modules/Inputs/msvc-vector-deleting-dtors/msvc-vector-deleting-dtors.h`
Defines `Base1` with `delete[]`, `Base2` with `delete`, `Derived` with virtual dtor, and `in_h_tests` using global and class `delete[]`. Role is MSVC vector-deleting-dtor/operator-delete lookup fixture. Risk/study: deletion form resolution is the point.

## `sources/llvm-project/clang/test/Modules/Inputs/multiple-include/a.h`
Includes `"x.h"`; one side of repeated-include test.

## `sources/llvm-project/clang/test/Modules/Inputs/multiple-include/b.h`
Debug pragma on macro `C_H`, includes `c.h`, and defines inline `get()` returning `c`. Role is repeated include guard/macro state test.

## `sources/llvm-project/clang/test/Modules/Inputs/multiple-include/c.h`
Guarded declaration `extern int c;`; shared payload.

## `sources/llvm-project/clang/test/Modules/Inputs/multiple-include/x.h`
Empty header. Presence-only include root.

## `sources/llvm-project/clang/test/Modules/Inputs/namespaces-left.h`
Defines many namespaces/functions/types around `@import namespaces_top;` to test namespace merging, overloads, anonymous namespaces, and pre/post-import additions. Role is left-side namespace merge fixture. Risk/study: many empty/repeated namespace openings are intentional.

## `sources/llvm-project/clang/test/Modules/Inputs/namespaces-right.h`
Right-side counterpart declaring different overloads/reopens of namespaces from `namespaces_top`, plus anonymous namespace classes. Role is cross-module namespace merge and overload resolution.

## `sources/llvm-project/clang/test/Modules/Inputs/namespaces-top.h`
Root namespace fixture with `N1/N2/N3`, `N12/N13`, `AddAndReexportBeforeImport`, and empty namespace. Role is common baseline imported by left/right. Risk/study: function pointer `p = &f` captures overload resolution.

## `sources/llvm-project/clang/test/Modules/Inputs/nested-template-default-arg-redecl/alias.h`
Guarded `alias_outer` with nested alias template `alias< = int>`. Role is nested-template default-arg redeclaration fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/nested-template-default-arg-redecl/alias1.h`
Includes `alias.h`; first redeclaration path.

## `sources/llvm-project/clang/test/Modules/Inputs/nested-template-default-arg-redecl/alias2.h`
Includes `alias.h`; second path.

## `sources/llvm-project/clang/test/Modules/Inputs/nested-template-default-arg-redecl/func.h`
Guarded `func_outer` with nested member template `func< = int>()`. Role is same default-arg redecl test for functions.

## `sources/llvm-project/clang/test/Modules/Inputs/nested-template-default-arg-redecl/func1.h`
Includes `func.h`; first path.

## `sources/llvm-project/clang/test/Modules/Inputs/nested-template-default-arg-redecl/func2.h`
Includes `func.h`; second path.

## `sources/llvm-project/clang/test/Modules/Inputs/nested-template-default-arg-redecl/strct.h`
Guarded `strct_outer` with nested class template `strct< = int>`. Role is nested-type default-arg redecl test.

## `sources/llvm-project/clang/test/Modules/Inputs/nested-template-default-arg-redecl/strct1.h`
Includes `strct.h`; first path.

## `sources/llvm-project/clang/test/Modules/Inputs/nested-template-default-arg-redecl/strct2.h`
Includes `strct.h`; second path.

## `sources/llvm-project/clang/test/Modules/Inputs/nested-template-default-arg-redecl/var.h`
Guarded `var_outer` with nested static variable template `var< = int>`. Role is variable-template default-arg redecl test.

## `sources/llvm-project/clang/test/Modules/Inputs/nested-template-default-arg-redecl/var1.h`
Includes `var.h`; first path.

## `sources/llvm-project/clang/test/Modules/Inputs/nested-template-default-arg-redecl/var2.h`
Includes `var.h`; second path.

## `sources/llvm-project/clang/test/Modules/Inputs/no-implicit-builds/b.h`
Guarded definition `int b;`; payload for no-implicit-build module tests.

## `sources/llvm-project/clang/test/Modules/Inputs/no-linkage/decls.h`
Declares aliasing, typedefs, using decls, struct, variable, namespace, enum, and overloaded functions with no linkage. Role is “names lacking linkage” debug/AST import fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/no-linkage/empty.h`
Empty header for no-linkage module setup.

## `sources/llvm-project/clang/test/Modules/Inputs/no-module-map/a.h`
Guarded `void a();`; simple header in directory lacking module map.

## `sources/llvm-project/clang/test/Modules/Inputs/no-module-map/b.h`
Guarded include of `a.h` plus `void b();`; consumer in same no-module-map scenario.

## `sources/llvm-project/clang/test/Modules/Inputs/no-undeclared-includes-builtins/glibc/stdio.h`
Includes `<stddef.h>`; fake glibc header for no-undeclared-includes builtins tests.

## `sources/llvm-project/clang/test/Modules/Inputs/no-undeclared-includes-builtins/libcxx/stddef.h`
`#include_next <stddef.h>`; fake libc++ wrapper in same scenario.

## `sources/llvm-project/clang/test/Modules/Inputs/no-undeclared-includes-builtins/libcxx/stdio.h`
`#include_next <stdio.h>`; fake libc++ wrapper for builtin-module include policy.

## `sources/llvm-project/clang/test/Modules/Inputs/non-ambiguous-enum/A.framework/Headers/a.h`
Includes `<A/a0.h>`; part of enum availability/non-ambiguity fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/non-ambiguous-enum/A.framework/Headers/a0.h`
Includes `<B/b.h>`; chain node reaching enum definition.

## `sources/llvm-project/clang/test/Modules/Inputs/non-ambiguous-enum/B.framework/Headers/b.h`
Defines `NSInteger`, forward `MyObjCEnum`, then enum with availability attributes. Role is non-ambiguous enum import/availability test. Risk/study: ObjC fixed-underlying-type enum spelling matters.

## `sources/llvm-project/clang/test/Modules/Inputs/non-module.h`
Guarded empty header representing a non-modular include target.

## `sources/llvm-project/clang/test/Modules/Inputs/normal-module-map/Umbrella/Umbrella.h`
Defines `int umbrella;` and includes `umbrella_sub.h`; standard umbrella-module payload.

## `sources/llvm-project/clang/test/Modules/Inputs/normal-module-map/Umbrella/umbrella_sub.h`
Defines `int umbrella_sub;`; umbrella subheader payload.

## `sources/llvm-project/clang/test/Modules/Inputs/normal-module-map/Umbrella2/Umbrella2.h`
Defines `int umbrella2;`; second umbrella root.

## `sources/llvm-project/clang/test/Modules/Inputs/normal-module-map/a1.h`
Defines `int a1;`; plain module-map payload.

## `sources/llvm-project/clang/test/Modules/Inputs/normal-module-map/a2.h`
Defines `int a2;`; sibling payload.

## `sources/llvm-project/clang/test/Modules/Inputs/normal-module-map/b1.h`
Defines `int b1;`; sibling payload.

## `sources/llvm-project/clang/test/Modules/Inputs/normal-module-map/nested/nested1.h`
Defines `int nested1;`; nested-header module-map payload.

## `sources/llvm-project/clang/test/Modules/Inputs/normal-module-map/nested/nested2.h`
Defines `int nested2;`; companion nested payload.

## `sources/llvm-project/clang/test/Modules/Inputs/normal-module-map/nested_umbrella/1.h`
Defines `int one;`; nested umbrella payload.

## `sources/llvm-project/clang/test/Modules/Inputs/normal-module-map/nested_umbrella/a-extras.h`
Defines `int extra_a;`; extra non-umbrella header under nested umbrella tests.

## `sources/llvm-project/clang/test/Modules/Inputs/normal-module-map/nested_umbrella/a.h`
Defines `int nested_umbrella_a;`; primary nested umbrella header.

## `sources/llvm-project/clang/test/Modules/Inputs/normal-module-map/nested_umbrella/b.h`
Defines `int nested_umbrella_b;`; sibling nested umbrella header.

## `sources/llvm-project/clang/test/Modules/Inputs/normal-module-map/nested_umbrella/decltype.h`
Defines `int decltype_val;`; extra header used to test unusual filenames/types in nested umbrellas.

## `sources/llvm-project/clang/test/Modules/Inputs/objc-category-2/Base.h`
Intentionally duplicates interface definition for `DVTSourceModel`; role is negative category merge test. Risk/study: expected duplicate-interface diagnostic.

## `sources/llvm-project/clang/test/Modules/Inputs/objc-category-2/Category.h`
Includes `Base.h` and adds category `Additions`; consumer that should hit duplicate base interface.

## `sources/llvm-project/clang/test/Modules/Inputs/objc-category-2/H3.h`
Includes `Base.h`; wrapper/control.

## `sources/llvm-project/clang/test/Modules/Inputs/objc-category-3/Base.h`
Defines `DVTSourceModel`; baseline for multiple categories without duplication error.

## `sources/llvm-project/clang/test/Modules/Inputs/objc-category-3/Category.h`
Adds category `Additions` to `DVTSourceModel`; one category source.

## `sources/llvm-project/clang/test/Modules/Inputs/objc-category-3/Category_B.h`
Adds category `AdditionsB` with different selector; second category source.

## `sources/llvm-project/clang/test/Modules/Inputs/objc-category-3/H3.h`
Includes `Base.h`; wrapper/control.

## `sources/llvm-project/clang/test/Modules/Inputs/objc-category/Base.h`
Defines `DVTSourceModel`; baseline for simple category tests.

## `sources/llvm-project/clang/test/Modules/Inputs/objc-category/Category.h`
Adds category `Additions`; simple category merge fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/objc-category/H3.h`
Includes `Base.h`; wrapper.

## `sources/llvm-project/clang/test/Modules/Inputs/objc-desig-init/A.h`
Imports `A2.h`; wrapper in designated initializer tests.

## `sources/llvm-project/clang/test/Modules/Inputs/objc-desig-init/A2.h`
Imports `Base.h` and defines subclass `A2`; designated-initializer inheritance fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/objc-desig-init/Base.h`
Declares `Base -initWithNibName:` marked `objc_designated_initializer`; base designated-init payload.

## `sources/llvm-project/clang/test/Modules/Inputs/objc-desig-init/X.h`
Imports `A2.h` and defines subclass `X`; consumer for designated-init diagnostics.

## `sources/llvm-project/clang/test/Modules/Inputs/objc-hidden/FakeUnavailableObjCFramework.framework/Headers/FakeUnavailableObjCFramework.h`
Includes `<X.h>` then declares unavailable `UnavailableObjCClass : NSObject`. Role is hidden/unavailable ObjC module visibility test. Risk/study: absurd availability versions intentionally force unavailability.

## `sources/llvm-project/clang/test/Modules/Inputs/objc-hidden/System/X.h`
Defines protocol and interface `NSObject`; fake system ObjC root used by previous header.

## `sources/llvm-project/clang/test/Modules/Inputs/objc-initializer/X.h`
Defines `NSString` and static constant string pointer `kSimDeviceIOGetInterface`; initializer-constant visibility fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/objc-method-redecl.h`
Defines interface `T` with duplicate `-test` method declarations. Role is method redeclaration merge test.

## `sources/llvm-project/clang/test/Modules/Inputs/objcAtKeywordMissingEnd.h`
Intentionally missing `@end` after `@interface MissingEnd` and stray `@`; parser recovery fixture. Risk/study: malformed ObjC syntax is required.

## `sources/llvm-project/clang/test/Modules/Inputs/objc_type_param.h`
Defines root class `Root`, generic `A<T,U>`, subclass `B<T,U>` with callback typedef using type params, and factory method. Role is ObjC type-parameter import/serialization test.

## `sources/llvm-project/clang/test/Modules/Inputs/odr/a.h`
Defines extern struct `Y` instance `y1`, enum `E`, struct `X` instance `x1`, template `F` with friend operator, and `f()`. Role is ODR mismatch fixture versus `b.h`. Risk/study: conflicting layouts/names intentionally provoke ODR hashing.

## `sources/llvm-project/clang/test/Modules/Inputs/odr/b.h`
Defines incompatible `Y`, enum `E`, same template `F`, and `g()`. Role is counterpart ODR mismatch source. Risk/study: conflicts are intentional.

## `sources/llvm-project/clang/test/Modules/Inputs/odr_hash-Friend/Bad.h`
Defines `iterator::Compare`/friend `Check` with explicit `return;`, then `Box` and instantiated `Box<> B;`. Role is one side of ODR-hash comparison. Risk/study: subtle body spelling changes should affect hashes.

## `sources/llvm-project/clang/test/Modules/Inputs/odr_hash-Friend/Box.h`
Defines clean `iterator` and `Box` without forcing instantiation; shared baseline for friend-ODR tests.

## `sources/llvm-project/clang/test/Modules/Inputs/odr_hash-Friend/Good.h`
Same as `Box.h` but instantiates `Box<> B;`; “good” side of ODR-hash comparison.

## `sources/llvm-project/clang/test/Modules/Inputs/odr_hash-Friend/M1.h`
Includes `Box.h` and defines `Peek()` constructing/testing `Box<>`. Role is one usage path that instantiates friend operations.

## `sources/llvm-project/clang/test/Modules/Inputs/odr_hash-Friend/M2.h`
Includes `Box.h` and defines `x()` with unused `Box<>`; usage path without calling `test()`.

## `sources/llvm-project/clang/test/Modules/Inputs/odr_hash-Friend/M3.h`
Includes `Box.h` and `M2.h`, then `Party()` constructing/testing `Box<>`. Role is merged usage path.

## `sources/llvm-project/clang/test/Modules/Inputs/odr_hash-Unresolved/Module2/include.h`
Includes `"Sub1/Z.h"`; one unresolved-ODR include path.

## `sources/llvm-project/clang/test/Modules/Inputs/odr_hash-Unresolved/Module2/not-include.h`
Includes `function.h` and `class.h`; alternate unresolved include path.

## `sources/llvm-project/clang/test/Modules/Inputs/odr_hash-Unresolved/Sub1/X.h`
Includes `"Sub1/Z.h"`; sibling include path.

## `sources/llvm-project/clang/test/Modules/Inputs/odr_hash-Unresolved/Sub1/Y.h`
Includes `"Sub1/Z.h"` and `"class.h"`; slightly different path for unresolved-name hashing.

## `sources/llvm-project/clang/test/Modules/Inputs/odr_hash-Unresolved/Sub1/Z.h`
Includes `"Sub2/A.h"` and `"Sub2/B.h"`; central node in unresolved-name include graph.

## `sources/llvm-project/clang/test/Modules/Inputs/odr_hash-Unresolved/Sub2/A.h`
Includes `"function.h"`; leaf include path.

## `sources/llvm-project/clang/test/Modules/Inputs/odr_hash-Unresolved/Sub2/B.h`
Also includes `"function.h"`; sibling leaf.

## `sources/llvm-project/clang/test/Modules/Inputs/odr_hash-Unresolved/class.h`
Defines template class `S` with member function `run()` calling `A::Check`. Role is unresolved-name ODR-hash fixture. Risk/study: repeated unresolved qualified call should hash stably.

## `sources/llvm-project/clang/test/Modules/Inputs/odr_hash-Unresolved/function.h`
Defines `namespace A { static void Check(int*, int) {} }`; resolves the prior qualified calls. Role is late-loaded resolution target.

## `sources/llvm-project/clang/test/Modules/Inputs/odr_hash-elaborated-types/first.h`
Includes `textual_time.h`; one side of elaborated-type ODR hashing.

## `sources/llvm-project/clang/test/Modules/Inputs/odr_hash-elaborated-types/second.h`
Includes `textual_stat.h`; other side with nested elaborated types.

## `sources/llvm-project/clang/test/Modules/Inputs/odr_hash-elaborated-types/textual_stat.h`
Guarded `struct stat` using `struct timespec` members, includes `textual_time.h`. Role is elaborated-type hashing with nested textual includes.

## `sources/llvm-project/clang/test/Modules/Inputs/odr_hash-elaborated-types/textual_time.h`
Guarded `struct timespec { };`; leaf type for elaborated-type hashing.

## `sources/llvm-project/clang/test/Modules/Inputs/odr_using_dependent_name/foo.h`
Template `bar` with `using Ty = int;`, and template `foo : bar<T>` using dependent `Ty` then declaring `baz(Ty)`. Role is dependent-using-name import test.

## `sources/llvm-project/clang/test/Modules/Inputs/oldname/new_name.h`
Defines `int same_api;`; used where module/header moved/renamed but API stays same.

## `sources/llvm-project/clang/test/Modules/Inputs/outofdate-rebuild/AppKit.h`
Imports `CoreVideo.h` and defines `struct B`; one node in out-of-date rebuild dependency graph.

## `sources/llvm-project/clang/test/Modules/Inputs/outofdate-rebuild/Cocoa.h`
Imports `Foundation.h` and `AppKit.h`, defines `struct A`; top-level graph node for rebuild ordering tests.

## `sources/llvm-project/clang/test/Modules/Inputs/outofdate-rebuild/CoreText.h`
Defines `struct C`; leaf in rebuild dependency graph.

## `sources/llvm-project/clang/test/Modules/Inputs/outofdate-rebuild/CoreVideo.h`
Imports `Foundation.h`, defines `struct E`; mid-graph dependency.

## `sources/llvm-project/clang/test/Modules/Inputs/outofdate-rebuild/Foundation.h`
Imports `CoreText.h`, defines `struct D`; foundational graph node.

## `sources/llvm-project/clang/test/Modules/Inputs/overloadable-attrs/a.h`
Defines functions overloaded by `enable_if` and `pass_object_size` attributes. Role is attribute-sensitive overload serialization/import test. Risk/study: declaration order intentionally varies to catch selection regressions.

## `sources/llvm-project/clang/test/Modules/Inputs/pch-config-macros/include/Mod1.h`
Config-sensitive `foo()` returns 42 or 43 based on `CONFIG1`. Role is PCH/module macro-config invalidation fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/pch-shared-module/mod.h`
Empty module header for shared-PCH/module tests.

## `sources/llvm-project/clang/test/Modules/Inputs/pch-shared-module/pch.h`
Includes `mod.h`; simple PCH wrapper.

## `sources/llvm-project/clang/test/Modules/Inputs/pch-typedef.h`
Typedefs `int pch_int;`; minimal PCH import payload.

## `sources/llvm-project/clang/test/Modules/Inputs/pch-used.h`
Imports `cstd.stdio` and `other_constants.dbl_max`, then inline `SPXTrace()` calls `fprintf(__stderrp, "")`. Role is PCH using imported modules/system constants.

## `sources/llvm-project/clang/test/Modules/Inputs/pch-with-module-name/A.h`
Comment-only header “in pch”; placeholder for PCH-with-module-name tests.

## `sources/llvm-project/clang/test/Modules/Inputs/pch-with-module-name/C.h`
Includes `D.h`; chain node in same test.

## `sources/llvm-project/clang/test/Modules/Inputs/pch-with-module-name/D.h`
Comment-only empty header; leaf.

## `sources/llvm-project/clang/test/Modules/Inputs/pch-with-module-name/test.h`
Includes `A.h`; top-level PCH input header.

## `sources/llvm-project/clang/test/Modules/Inputs/point.h`
Defines `struct Point { int x, y; };`; generic simple type payload.

## `sources/llvm-project/clang/test/Modules/Inputs/pr19692/AIX.h`
Undefines `INT64_MAX`; AIX-specific macro-state regression fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/pr19692/Blah.h`
Includes `"stdint.h"`; chain node in macro-undef regression.

## `sources/llvm-project/clang/test/Modules/Inputs/pr19692/TBlah.h`
Includes `Blah.h` and uses `INT64_MAX`; consumer that should observe correct macro state.

## `sources/llvm-project/clang/test/Modules/Inputs/pr19692/TFoo.h`
Empty placeholder in same PR19692 suite.

## `sources/llvm-project/clang/test/Modules/Inputs/pr19692/stdint.h`
Defines `INT64_MAX 42`; fake stdint payload for previous macro-state tests.

## `sources/llvm-project/clang/test/Modules/Inputs/pragma_pack_set.h`
`#pragma pack (1)` only; used to test pragma state import and restoration.

## `sources/llvm-project/clang/test/Modules/Inputs/prebuilt-implicit-module/a.h`
Defines `const int a = 1;`; payload for prebuilt implicit module tests.

## `sources/llvm-project/clang/test/Modules/Inputs/prebuilt-module/a.h`
Same `const int a = 1;`; payload for explicit prebuilt module tests.

## `sources/llvm-project/clang/test/Modules/Inputs/preprocess-decluse/a.h`
Comment-only header. Role is preprocessor declare-use fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/preprocess-decluse/b.h`
Includes `a.h`; simple transitive dependency in preprocessor tests.

## `sources/llvm-project/clang/test/Modules/Inputs/preprocess-prefix.h`
Declares `left_and_right(int *)` then imports `diamond_left.h`; prefix-header fixture mixing decl and import.

## `sources/llvm-project/clang/test/Modules/Inputs/preprocess/a.h`
Includes `c.h` and declares `T a();`; one branch of preprocess-with-modules test.

## `sources/llvm-project/clang/test/Modules/Inputs/preprocess/b.h`
Includes `c.h` and declares `T b();`; sibling branch.

## `sources/llvm-project/clang/test/Modules/Inputs/preprocess/c.h`
Guarded `using T = int;`; shared type alias for preprocess tests.

## `sources/llvm-project/clang/test/Modules/Inputs/preprocess/file.h`
Includes `other.h`, forward declares/typedefs `__FILE`/`foo`, includes `fwd.h`, and defines `FILE`/`bar`. Role is preprocessor import with forward decl/type alias interactions. Risk/study: ordering of incomplete types matters.

## `sources/llvm-project/clang/test/Modules/Inputs/preprocess/file2.h`
Includes `file.h` and declares `extern int file2;`; consumer verifying imported typedefs survive.

## `sources/llvm-project/clang/test/Modules/Inputs/preprocess/fwd.h`
Typedefs `struct foo foo;` and forward declares `struct __FILE;`; forward-decl payload for previous header.

## `sources/llvm-project/clang/test/Modules/Inputs/preprocess/other.h`
Comment-only empty header. Presence-only.

## `sources/llvm-project/clang/test/Modules/Inputs/private/common.h`
Guarded `typedef int common;`; shared payload for public/private-header tests.

## `sources/llvm-project/clang/test/Modules/Inputs/private/private1.h`
Includes `common.h`, defines `mitts_off1` and global `hidden_variable1`; private-header payload intended to leak into public wrapper.

## `sources/llvm-project/clang/test/Modules/Inputs/private/private2.h`
Same pattern for `mitts_off2` / `hidden_variable2`; second private payload.

## `sources/llvm-project/clang/test/Modules/Inputs/private/public1.h`
Includes `private1.h`, defines `use_this1` and global `public_variable1`; public header depending on private type.

## `sources/llvm-project/clang/test/Modules/Inputs/private/public2.h`
Includes `private2.h`, defines `use_this2` and global `public_variable2`; second public/private pair.

## `sources/llvm-project/clang/test/Modules/Inputs/private0/common.h`
Duplicate `common` typedef in split-directory variant of private-header tests.

## `sources/llvm-project/clang/test/Modules/Inputs/private1/private1.h`
Split-directory copy of `private1.h`; same role in alternate search-path layout.

## `sources/llvm-project/clang/test/Modules/Inputs/private1/public1.h`
Split-directory copy of `public1.h`; same role.

## `sources/llvm-project/clang/test/Modules/Inputs/private2/private2.h`
Split-directory copy of `private2.h`; same role.

## `sources/llvm-project/clang/test/Modules/Inputs/private2/public2.h`
Split-directory copy of `public2.h`; same role.

## `sources/llvm-project/clang/test/Modules/Inputs/private3/private.h`
Guarded declaration `void priv();`; private function payload.

## `sources/llvm-project/clang/test/Modules/Inputs/private3/public.h`
Includes `private.h` and defines `pub()` calling `priv()`. Role is public header depending on private declaration. Risk/study: tests whether private-use leaks.

## `sources/llvm-project/clang/test/Modules/Inputs/protocol-redefinition/Base.framework/Headers/Base.h`
Defines protocol `Foo`; base framework protocol payload.

## `sources/llvm-project/clang/test/Modules/Inputs/protocol-redefinition/Kit.framework/Headers/Kit.h`
Imports `<Base/Base.h>` then redeclares protocol `Foo` identically. Role is protocol redefinition merge/recovery fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/ptrauth-include-from-darwin/ptrauth.h`
Declares `void foo();`; dummy header representing ptrauth module.

## `sources/llvm-project/clang/test/Modules/Inputs/ptrauth-include-from-darwin/stddef.h`
`@import ptrauth;`; tests Darwin stddef importing ptrauth.

## `sources/llvm-project/clang/test/Modules/Inputs/rec-types/a.h`
Includes `"b.h"`; one node in recursive-types chain.

## `sources/llvm-project/clang/test/Modules/Inputs/rec-types/b.h`
Includes `"c.h"`; middle node.

## `sources/llvm-project/clang/test/Modules/Inputs/rec-types/c.h`
Defines `struct some_descriptor` with self-referential function pointer and `key`; payload for recursive type/module import tests.

## `sources/llvm-project/clang/test/Modules/Inputs/recursive1.h`
Includes `recursive2.h`; one half of textual include cycle.

## `sources/llvm-project/clang/test/Modules/Inputs/recursive2.h`
Includes `recursive1.h`; other half. Risk/study: cycle handling.

## `sources/llvm-project/clang/test/Modules/Inputs/recursive_visibility_a1_inner.h`
Defines `A1_Inner::X` and `f(X)`; inner submodule visible via recursive imports.

## `sources/llvm-project/clang/test/Modules/Inputs/recursive_visibility_a2_more_inner.h`
Defines `A2_More_Inner::X` and `f(X)`; similar for second branch.

## `sources/llvm-project/clang/test/Modules/Inputs/recursive_visibility_b.h`
Imports `recursive_visibility_a1.inner` and `recursive_visibility_a2`; bridge module in recursive visibility tests.

## `sources/llvm-project/clang/test/Modules/Inputs/recursive_visibility_c.h`
Imports `recursive_visibility_b` and template `g<Y>()` calling `f` on types from both branches. Role is proving recursive visibility of names after import.

## `sources/llvm-project/clang/test/Modules/Inputs/redecl-add-after-load-decls.h`
Declares incomplete `A`/`B`, extern vars/functions, namespace/class-scoped counterparts, imports `redecl_add_after_load_top`, and forms typedefs/constexpr uses before definitions are loaded. Role is add-redecl-after-load regression. Risk/study: late-added definitions must backfill earlier uses.

## `sources/llvm-project/clang/test/Modules/Inputs/redecl-add-after-load-top.h`
Defines `struct C` with nested `A`, static variable, static constexpr function declarations. Role is imported declaration shell later completed elsewhere.

## `sources/llvm-project/clang/test/Modules/Inputs/redecl-add-after-load.h`
Defines `A`, variables/functions, namespace `N`, imports top header and completes `C::A`, `C::variable`, `C::function`, plus analogous `D`. Role is completion side of previous late-load test.

## `sources/llvm-project/clang/test/Modules/Inputs/redecl-found-building-chains/a.h`
Forward declares `struct A;`; one chain node.

## `sources/llvm-project/clang/test/Modules/Inputs/redecl-found-building-chains/b.h`
Forward declares then defines `A`; intended to avoid loading definition too early.

## `sources/llvm-project/clang/test/Modules/Inputs/redecl-found-building-chains/c.h`
Forward declares `A`; another chain node.

## `sources/llvm-project/clang/test/Modules/Inputs/redecl-found-building-chains/d.h`
Includes `a.h`, redeclares `A`, includes `b.h`, redeclares, includes `c.h`, redeclares again. Role is canonical-decl/definition discovery regression.

## `sources/llvm-project/clang/test/Modules/Inputs/redecl-merge-bottom-prefix.h`
Forward declares `DeclaredThenLoaded`; prefix header ensuring later-loaded decl is visible. Role is bottom-module visibility helper.

## `sources/llvm-project/clang/test/Modules/Inputs/redecl-merge-bottom.h`
Imports left/right modules and redeclares many ObjC classes/protocols/structs, plus `refers_to_C4` and `DeclaredThenLoaded`. Role is bottom of large redeclaration-merge graph. Risk/study: visibility after dependency loading is key.

## `sources/llvm-project/clang/test/Modules/Inputs/redecl-merge-left-left.h`
Imports `redecl_merge_left`, redeclares `C4`, `ClassWithDef`, and declares `accept_a_C4`. Role is additional left-side merge layer.

## `sources/llvm-project/clang/test/Modules/Inputs/redecl-merge-left.h`
Large left-side redeclaration fixture: repeated class/protocol/struct forward decls, ObjC `B`, typedefs `T1/T2`, functions/vars, explicit submodule entities, `DeclaredThenLoaded`, and `eventually_noreturn2`. Role is one half of redeclaration merge matrix. Risk/study: duplicated/partial declarations are deliberate.

## `sources/llvm-project/clang/test/Modules/Inputs/redecl-merge-right.h`
Right-side counterpart defining `Super`, `A : Super`, repeated protocols, structs, typedefs, overloaded/static functions, vars, import of explicit submodule, `ClassWithDef`, and noreturn attrs. Role is the other half of redeclaration merge matrix. Risk/study: mismatched storage class and typedef conflicts are intentional merge cases.

## `sources/llvm-project/clang/test/Modules/Inputs/redecl-merge-top-explicit.h`
Declares `Explicit`, `explicit_func`, defines `explicit_struct`, macro `ONE`, and typedef `my_struct_ref`. Role is explicit submodule imported by right side.

## `sources/llvm-project/clang/test/Modules/Inputs/redecl-merge-top.h`
Root redeclaration fixture with repeated `A`, `B`, `P1/P2`, `S1/S2`, `func1`, and `eventually_noreturn`. Role is common baseline imported by left/right.

## `sources/llvm-project/clang/test/Modules/Inputs/redecl-templates/a.h`
Declares partial/explicit specializations for class template `A`, function template `f`, and variable template `v`. Role is template redeclaration fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/redecl_namespaces_left.h`
Defines `namespace A { int i; }`; left namespace redecl payload.

## `sources/llvm-project/clang/test/Modules/Inputs/redecl_namespaces_right.h`
Defines `namespace A { int j; }`; right namespace redecl payload.

## `sources/llvm-project/clang/test/Modules/Inputs/redeclarations_left.h`
Forward declares `NSObject`; left-side ObjC redeclaration seed.

## `sources/llvm-project/clang/test/Modules/Inputs/redeclarations_right.h`
Defines `@interface NSObject`; right-side completion of prior forward decl.

## `sources/llvm-project/clang/test/Modules/Inputs/redecls/a.h`
Defines `AA` then `@class AA;`; same-header class redeclaration test.

## `sources/llvm-project/clang/test/Modules/Inputs/redecls/b.h`
Just `@class AA;`; companion declaration source.

## `sources/llvm-project/clang/test/Modules/Inputs/relative-dep-gen-1.h`
Comment-only empty header; relative dependency-generation fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/relative-dep-gen-2.h`
Second empty depgen header.

## `sources/llvm-project/clang/test/Modules/Inputs/relative-import-path/A.h`
Includes `"B.h"`; one node in relative import path chain.

## `sources/llvm-project/clang/test/Modules/Inputs/relative-import-path/B.h`
Includes `"C.h"`; middle node.

## `sources/llvm-project/clang/test/Modules/Inputs/relative-import-path/C.h`
Comment-only leaf. Role is relative path resolution terminus.

## `sources/llvm-project/clang/test/Modules/Inputs/require-modular-includes/A.framework/Headers/A.h`
Includes `"B/B.h"`; top framework in require-modular-includes tests. Risk/study: quoted include must map to modular header.

## `sources/llvm-project/clang/test/Modules/Inputs/require-modular-includes/AnotherModule.h`
Comment-only header representing another module’s public header.

## `sources/llvm-project/clang/test/Modules/Inputs/require-modular-includes/AnotherModuleExcluded.h`
Comment-only excluded header for modular-include policy tests.

## `sources/llvm-project/clang/test/Modules/Inputs/require-modular-includes/B.framework/Headers/B.h`
Includes `"C.h"`; subframework/header path in modular-include tests.

## `sources/llvm-project/clang/test/Modules/Inputs/require-modular-includes/C.h`
Comment-only leaf header.

## `sources/llvm-project/clang/test/Modules/Inputs/require-modular-includes/ExcludedFromAnotherModule.framework/Headers/ExcludedFromAnotherModule.h`
Includes `"AnotherModuleExcluded.h"`; intentional excluded-header use fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/require-modular-includes/FromAnotherModule.framework/Headers/FromAnotherModule.h`
Includes `"AnotherModule.h"`; positive cross-module include fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/require-modular-includes/FromImportedModuleFail.framework/Headers/FromImportedModuleFail.h`
Includes `"NotInModule.h"`; negative modular-include fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/require-modular-includes/FromImportedModuleOK.framework/Headers/FromImportedModuleOK.h`
Includes `"FromImportedModuleOK2.h"`; positive same-module include fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/require-modular-includes/FromImportedModuleOK.framework/Headers/FromImportedModuleOK2.h`
Comment-only leaf for prior positive include.

## `sources/llvm-project/clang/test/Modules/Inputs/require-modular-includes/FromImportedSubModule.framework/Headers/Header.h`
Includes `"NotInModule.h"`; tests include-from-imported-submodule policy.

## `sources/llvm-project/clang/test/Modules/Inputs/require-modular-includes/FromNonModularSubframework.framework/Frameworks/Subframework.framework/Headers/Subframework.h`
Empty subframework header in non-modular-subframework scenario.

## `sources/llvm-project/clang/test/Modules/Inputs/require-modular-includes/FromNonModularSubframework.framework/Headers/FromNonModularSubframework.h`
Includes `"Subframework/Subframework.h"`; tests non-modular subframework include policy.

## `sources/llvm-project/clang/test/Modules/Inputs/require-modular-includes/FromSubframework.framework/Frameworks/Subframework.framework/Headers/Subframework.h`
Comment-only subframework header in positive modular case.

## `sources/llvm-project/clang/test/Modules/Inputs/require-modular-includes/FromSubframework.framework/Headers/FromSubframework.h`
Includes `"Subframework/Subframework.h"`; positive subframework modular-include case.

## `sources/llvm-project/clang/test/Modules/Inputs/require-modular-includes/FromUmbrella.framework/Headers/FromUmbrella.h`
Includes `"umbrella/foo.h"` and `"umbrella/bar/bar.h"`; umbrella directory include policy fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/require-modular-includes/IncludeExcluded.framework/Headers/Excluded.h`
Comment-only excluded header.

## `sources/llvm-project/clang/test/Modules/Inputs/require-modular-includes/IncludeExcluded.framework/Headers/IncludeExcluded.h`
Includes `"Excluded.h"`; tests excluded-header include policy.

## `sources/llvm-project/clang/test/Modules/Inputs/require-modular-includes/NotFramework.h`
Imports `"NotInModule.h"`; non-framework include policy fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/require-modular-includes/NotInModule.h`
Comment-only non-modular header; forbidden target in several require-modular tests.

## `sources/llvm-project/clang/test/Modules/Inputs/require-modular-includes/umbrella/bar/bar.h`
Comment-only nested umbrella file.

## `sources/llvm-project/clang/test/Modules/Inputs/require-modular-includes/umbrella/foo.h`
Comment-only umbrella file.

## `sources/llvm-project/clang/test/Modules/Inputs/self-import-header/af.framework/Headers/a1.h`
Imports `DepBuiltin` then declares ObjC `Foo`; self-import-header fixture with dependency on builtin module.

## `sources/llvm-project/clang/test/Modules/Inputs/self-import-header/af.framework/Headers/a2.h`
Imports `"a1.h"`; self/header cycle fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/self-import-header/depend_builtin/h1.h`
Includes `<float.h>`; dependent builtin-header payload for self-import tests.

## `sources/llvm-project/clang/test/Modules/Inputs/self-referencing-lambda/a.h`
Defines `f()` with init-capture lambda `[xm = x]{}`; self-referencing-lambda/module serialization regression. Risk/study: C++14 lambda capture AST.

## `sources/llvm-project/clang/test/Modules/Inputs/separate_map_tree/maps/modulea.map`
Defines modules `D` and `A`, with `A` using `C`, plus extern modules `B`/`C`; map-tree path-resolution fixture. Risk/study: headers live in sibling `src/` tree.

## `sources/llvm-project/clang/test/Modules/Inputs/separate_map_tree/maps/moduleb.map`
Defines module `B` with public `public-in-b.h` and private `public-in-c.h`; intentional odd ownership for tests.

## `sources/llvm-project/clang/test/Modules/Inputs/separate_map_tree/maps/modulec.map`
Defines module `C` with public `public-in-c.h` and private `public-in-b.h/private-in-c.h`; counterpart to `B` for map-tree ownership tests.

## `sources/llvm-project/clang/test/Modules/Inputs/separate_map_tree/src/common.h`
Guarded `const int common = 2;`; shared payload in separate-map-tree tests.

## `sources/llvm-project/clang/test/Modules/Inputs/separate_map_tree/src/private-in-c.h`
Guarded `const int c_ = 2;`; private payload for module `C`.

## `sources/llvm-project/clang/test/Modules/Inputs/separate_map_tree/src/public-in-b.h`
Guarded `const int b = 3;`; public payload for `B`.

## `sources/llvm-project/clang/test/Modules/Inputs/separate_map_tree/src/public-in-c.h`
Guarded `const int c = 2;`; public payload for `C`.

## `sources/llvm-project/clang/test/Modules/Inputs/set-pure-crash/a.h`
Pragma-once `Tag`, abstract template `Base`, and `Base<Tag> bar();`; base of set-pure-crash regression.

## `sources/llvm-project/clang/test/Modules/Inputs/set-pure-crash/b.h`
Includes `a.h` and `c.h`, defines template `foo`, and class `Child : Base<Tag>` whose `func()` calls `foo([](){})`. Role is pure-virtual/lambda/template crash regression.

## `sources/llvm-project/clang/test/Modules/Inputs/set-pure-crash/c.h`
Pragma-once template `simple`; helper constraint/default template arg for prior file.

## `sources/llvm-project/clang/test/Modules/Inputs/shadow/A1/A.h`
Defines `A1_A_h`; header shadowing fixture path 1.

## `sources/llvm-project/clang/test/Modules/Inputs/shadow/A1/A1.h`
Empty companion header in shadow path 1.

## `sources/llvm-project/clang/test/Modules/Inputs/shadow/A2/A.h`
Defines `A2_A_h`; header shadowing fixture path 2.

## `sources/llvm-project/clang/test/Modules/Inputs/shadow/A2/A2.h`
Empty companion header in shadow path 2.

## `sources/llvm-project/clang/test/Modules/Inputs/shadowed-submodule/A1/Foo.h`
Includes `<stdarg.h>` and expects module build error; one side of shadowed-submodule regression. Risk/study: should bind to problematic `A` module.

## `sources/llvm-project/clang/test/Modules/Inputs/shadowed-submodule/A1/sys/A.h`
Includes `<sys/A2.h>`; system-subdir header for shadowed module path 1.

## `sources/llvm-project/clang/test/Modules/Inputs/shadowed-submodule/A1/sys/A2.h`
Comment-only leaf in shadowed submodule path 1.

## `sources/llvm-project/clang/test/Modules/Inputs/shadowed-submodule/A2/Foo.h`
Includes `<stdarg.h>` without expected error; path 2 control.

## `sources/llvm-project/clang/test/Modules/Inputs/shadowed-submodule/A2/sys/A.h`
Includes `<sys/A2.h>`; path 2 system header.

## `sources/llvm-project/clang/test/Modules/Inputs/shadowed-submodule/A2/sys/A2.h`
Comment-only leaf in path 2.

## `sources/llvm-project/clang/test/Modules/Inputs/static_assert/a.h`
Defines class `S` with `static_assert(4 == 4);`; trivial static-assert serialization fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/stress1/common.h`
Large stress header with overloads, nested templates/classes, constructors, pragma weak declarations, and many entities under `N00/N01`. Role is high-volume merge/import stress. Risk/study: breadth, not specific semantics, is the test objective.

## `sources/llvm-project/clang/test/Modules/Inputs/stress1/m00.h`
Includes `common.h`; simple submodule member in stress suite.

## `sources/llvm-project/clang/test/Modules/Inputs/stress1/m01.h`
Includes `common.h` and inline `m01_special_members()` returning `N00::S01();`; triggers special-member use in one module.

## `sources/llvm-project/clang/test/Modules/Inputs/stress1/m02.h`
Includes `common.h`; simple submodule member.

## `sources/llvm-project/clang/test/Modules/Inputs/stress1/m03.h`
Includes `common.h`; simple submodule member.

## `sources/llvm-project/clang/test/Modules/Inputs/stress1/merge00.h`
Optionally includes `merge_no_reexport.h`, then `common.h` and all `m0*` headers, defines `g()`/`h()`, and adds more weak declarations. Role is merged stress consumer. Risk/study: combines macro/pragma/type/function merges.

## `sources/llvm-project/clang/test/Modules/Inputs/stress1/merge_no_reexport.h`
Includes `m00.h`..`m03.h`; variant merge path without reexport. Role is alternate stress aggregation.

## `sources/llvm-project/clang/test/Modules/Inputs/string_names/a.h`
Guarded `const int a = 2;`; payload for string-named modules.

## `sources/llvm-project/clang/test/Modules/Inputs/string_names/b.h`
Guarded `const int b = 3;`; sibling.

## `sources/llvm-project/clang/test/Modules/Inputs/string_names/c.h`
Guarded `const int c = 2;`; sibling.

## `sources/llvm-project/clang/test/Modules/Inputs/string_names/sub.h`
Guarded `const int sub = 2;`; submodule payload.

## `sources/llvm-project/clang/test/Modules/Inputs/subdir/subdir.h`
Declares `const char *getSubdir(void);`; simple subdirectory include payload.

## `sources/llvm-project/clang/test/Modules/Inputs/subdirectory-module-maps-working-dir/subdir_module/h1.h`
Declares `int bar(void);`; used with working-directory-sensitive subdirectory module maps.

## `sources/llvm-project/clang/test/Modules/Inputs/submodule-in-private-mmap/A.framework/Headers/A.h`
Comment-only public header. Presence for submodule-in-private-modulemap tests.

## `sources/llvm-project/clang/test/Modules/Inputs/submodule-in-private-mmap/A.framework/Headers/SomeSub.h`
Empty public subheader in same suite.

## `sources/llvm-project/clang/test/Modules/Inputs/submodule-in-private-mmap/A.framework/PrivateHeaders/APrivate.h`
Empty private header; actual target of private modulemap/submodule tests.

## `sources/llvm-project/clang/test/Modules/Inputs/submodule-visibility/a.h`
Defines `int n`, checks `B` undefined, defines `A`, includes `c.h`. Role is one submodule controlling macro/name leakage. Risk/study: macro leakage is the test.

## `sources/llvm-project/clang/test/Modules/Inputs/submodule-visibility/b.h`
Defines `int m = n`, includes `other.h` and `c.h`, warns if `A` leaked, defines `B`, and template `b_template` referencing `N::C::f`. Role is visibility/leakage consumer.

## `sources/llvm-project/clang/test/Modules/Inputs/submodule-visibility/c.h`
Guarded `struct C {};`; shared type in submodule visibility tests.

## `sources/llvm-project/clang/test/Modules/Inputs/submodule-visibility/cycle1.h`
Guarded include cycle with `cycle2.h`, defines `C1`. Role is cyclic submodule visibility fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/submodule-visibility/cycle2.h`
Guarded include cycle back to `cycle1.h`, defines `C2`. Companion cycle fixture.

## `sources/llvm-project/clang/test/Modules/Inputs/submodule-visibility/other.h`
Includes `c.h`, defines namespace `N::C` with templated static `f`. Role is external helper loaded by `b.h`.

## `sources/llvm-project/clang/test/Modules/Inputs/suppress...`
