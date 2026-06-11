## `sources/llvm-project/clang/test/Sema/main-no-return-c89-1.c`
- Purpose: verifies C89 `main` without an explicit `return` under `-pedantic` and `-Wmain-return-type`.
- Key config: three `RUN:` lines vary `-Wmain-return-type` / `-Wno-main-return-type`; `expected-warning` requires the specific “implicit '0' return value from 'main' is a C99 extension” diagnostic.
- Integration/risk/study: this is a Sema regression for standards-mode warning gating; brittle mainly to diagnostic wording or warning-group ownership changes.

## `sources/llvm-project/clang/test/Sema/main-no-return-c89-2.c`
- Purpose: checks that `int main()` ending only through `exit(1)` does not trigger `-Wmain-return-type`.
- Key symbols: hand-declared `void exit(int);`, constant `if (1)` path, `expected-no-diagnostics`.
- Integration/risk/study: exercises noreturn-like control-flow reasoning without including headers; if Clang’s path analysis for guaranteed exit changes, this test will move.

## `sources/llvm-project/clang/test/Sema/main-no-return-c89-3.c`
- Purpose: baseline case that explicit `return 0;` in C89 `main` is always accepted.
- Key config: `-Wmain-return-type`, `expected-no-diagnostics`.
- Integration/risk/study: simple control sample for the `main-no-return` series; low risk except if warning plumbing regresses globally.

## `sources/llvm-project/clang/test/Sema/many-logical-ops.c`
- Purpose: stress-tests semantic evaluation of a very long `&&` chain to prevent stack overflow.
- Key symbols: `foo(int x)` returns an expression consisting of hundreds of `x &&`.
- Integration/risk/study: this is not about diagnostics but parser/Sema recursion depth; useful when studying constant-folding / expression-walk implementation limits.

## `sources/llvm-project/clang/test/Sema/many-parameters.c`
- Purpose: regression for handling functions with at least 256 parameters, crossing the `ParmVarDecl` fast-path/slow-path boundary noted in the comment.
- Key symbols: declaration of `foo` with `x0` through `x299`; `RUN:` uses `-std=c99`.
- Integration/risk/study: crash-only test tied to AST storage strategy; diagnostics are irrelevant here, so implementation refactors must still preserve non-crashing behavior.

## `sources/llvm-project/clang/test/Sema/matrix-cast.c`
- Purpose: validates explicit cast rules for experimental matrix types enabled by `-fenable-matrix`.
- Key symbols: many `typedef ... __attribute__((matrix_type(r, c)))`; `f1` and `f2` cover legal same-shape element casts and illegal shape/scalar/vector/pointer conversions.
- Dependencies/integration: depends on matrix-type semantic checking and diagnostic text including spelled-out aka types; risk is high brittleness because errors embed full pretty-printed attributed types.

## `sources/llvm-project/clang/test/Sema/matrix-col-major-builtin-disable.c`
- Purpose: ensures column-major builtins are rejected when compilation uses `-fmatrix-memory-layout=row-major`.
- Key symbols: `__builtin_matrix_column_major_load` and `_store`; single matrix typedef `sx5x10_t`.
- Integration/risk/study: this is a feature-flag interaction test for builtins, not general matrix typing; changes to option naming or diagnostic wording will affect it.

## `sources/llvm-project/clang/test/Sema/matrix-type-builtins.c`
- Purpose: exhaustive semantic validation for matrix builtins and the `matrix_type` attribute spelling.
- Key symbols/config: GNU and `[[clang::matrix_type]]` forms, deprecated declaration-site form, `__builtin_matrix_transpose`, `__builtin_matrix_column_major_load`, `__builtin_matrix_column_major_store`.
- Integration/risk/study: covers subject restrictions, constant-expression bounds, pointer element validation, stride rules, return type compatibility, and void-return misuse; this is a core Sema acceptance matrix for matrix builtins and is intentionally wording-sensitive.

## `sources/llvm-project/clang/test/Sema/matrix-type-operators.c`
- Purpose: validates operator semantics on matrix types: `+`, `-`, `*`, `/`, compound assignments, indexing, and element access.
- Key symbols: shape-specific typedefs like `sx5x10_t`, `sx10x5_t`, `sx10x10_t`; helper `get_matrix()` for rvalue/non-assignable indexing cases.
- Integration/risk/study: covers dimension compatibility, element-type compatibility, scalar-vs-matrix rules, unsupported matrix/matrix division, and subscript diagnostics; strong regression coverage for expression typing and lvalue rules.

## `sources/llvm-project/clang/test/Sema/member-reference.c`
- Purpose: checks member access diagnostics and array-to-pointer decay with `->`.
- Key symbols: `struct simple`, `struct S`, functions `f`, `g`, `PR17762`.
- Integration/risk/study: `s[1]; s->i` is valid because arrays decay to pointers, while `c->i` on a plain struct value must diagnose with a fix-it hint toward `.`; good for studying Clang’s member-reference base-type checks.

## `sources/llvm-project/clang/test/Sema/memset-invalid-1.c`
- Purpose: verifies suspicious `memset` size diagnostics when the pointee type and `sizeof` operand disagree.
- Key symbols: incomplete pointer typedef `incomplete`, manual `memset` prototype, call `memset(query, 0, sizeof(query))`.
- Integration/risk/study: tests builtin knowledge layered over user declarations; note message includes both warning and remediation note about dereferencing/multiplying by element count.

## `sources/llvm-project/clang/test/Sema/memset-invalid.c`
- Purpose: checks builtin-library redeclaration diagnostics for `memset`.
- Key symbols: incorrect declaration `char memset(void);`, call site `return memset();`.
- Integration/risk/study: tied to Clang’s libc builtin signature table; useful when tracing how builtin declarations coexist with user prototypes.

## `sources/llvm-project/clang/test/Sema/merge-decls.c`
- Purpose: broad regression suite for C declaration merging, redefinition, incomplete-array compatibility, K&R definitions, vector/complex redecls, and invalid member references in constant expressions.
- Key symbols: `foo`, `funcdef*`, `f`, vector typedefs `Vi2`/`Vf2`, `test1_*` through `test8_gh62447`.
- Integration/risk/study: this file exercises many declaration-merging corners in one place; brittle because it depends on exact compatibility rules for arrays, prototypes, old-style defs, and tentative definitions.

## `sources/llvm-project/clang/test/Sema/microsoft-varargs.c`
- Purpose: validates parsing/semantics of MS CRT-style varargs macros for ARM/ARM64 Windows targets in both C and C++.
- Key symbols/config: target triples for thumbv7/aarch64 Windows MSVC, macros `_VA_ALIGN`, `_SLOTSIZEOF`, `_APALIGN`, `__crt_va_start`, and C++ reference-blocking templates.
- Integration/risk/study: this is mostly a front-end compatibility parse test for target predefined macros and calling-convention declarations like `__cdecl`; note the ARM64 macro body intentionally contains target-specific token patterns.

## `sources/llvm-project/clang/test/Sema/mingw-macro-qualified-type.c`
- Purpose: ensures builtin attributes like `__stdcall` are not mistaken for user macros during macro-qualified type wrapping on MinGW.
- Key symbols: `WINAPI`, `CALLBACK`, function-pointer typedef `PSYMBOLSERVERCALLBACKPROC`.
- Integration/risk/study: protects token/source-location handling in qualified-type printing and macro attribution; no diagnostics expected.

## `sources/llvm-project/clang/test/Sema/mips-interrupt-attr.c`
- Purpose: validates MIPS `interrupt` attribute parsing, argument checking, target-specific accepted strings, and incompatibility with `mips16`.
- Key symbols: many `foo*` functions with `interrupt(...)`, plus invalid application to variable `test`.
- Integration/risk/study: this is target ABI policy encoded in Sema; diagnostics distinguish parse errors, unsupported arguments, wrong return/parameter shape, and mutually exclusive attributes.

## `sources/llvm-project/clang/test/Sema/mips16_attr_allowed.c`
- Purpose: checks accepted use and misuse of `mips16` / `nomips16` on MIPS targets.
- Key symbols: declarations/definitions with both attributes, bad argument-count examples, and invalid application to variables `a`/`b`.
- Integration/risk/study: centered on attribute subject and arity validation, not codegen.

## `sources/llvm-project/clang/test/Sema/mips16_attr_not_allowed.c`
- Purpose: verifies non-MIPS targets treat `mips16` / `nomips16` as unknown attributes.
- Key config: x86_64 triple, `expected-warning` for ignored attributes.
- Integration/risk/study: confirms target gating occurs before semantic acceptance.

## `sources/llvm-project/clang/test/Sema/misleading-pragma-align-pack-diagnostics.c`
- Purpose: tests warning quality around `#pragma align` / `#pragma pack` state leaking into included files.
- Key config: two runs with `ALIGN_SET_HERE` and `RECORD_ALIGN`; includes `pragma-align-pack1.h`.
- Integration/risk/study: diagnostic-source-location test for pragma state stacks; depends on include-boundary tracking rather than layout semantics alone.

## `sources/llvm-project/clang/test/Sema/missing-dllimport.c`
- Purpose: ensures inline definition of a `dllimport` function does not trigger a missing-`dllimport` redeclaration complaint.
- Key symbols: `__declspec(dllimport) int __cdecl foo(void);` followed by inline definition.
- Integration/risk/study: Windows/MS extension compatibility check; low surface area.

## `sources/llvm-project/clang/test/Sema/missing-field-initializers.c`
- Purpose: exercises `-Wmissing-field-initializers` across ordinary structs, designators, nested unions, anonymous structs, bitfields, and flexible array members.
- Key symbols: `Foo`, `Three`, `data[]`, `noNamedImplicit[]`, and GH66300 case `struct S { int f0; int f1[]; }`.
- Integration/risk/study: important nuance is that designators suppress the warning and flexible-array members should not trigger it; useful when studying aggregate-init walk rules.

## `sources/llvm-project/clang/test/Sema/mms-bitfields.c`
- Purpose: checks Microsoft bitfield packing behavior and the optional warning `-Wms-bitfield-padding`.
- Key config: `-fms-layout-compatibility=microsoft`, `#pragma pack(push,1)`, size assertions via negative-array trick.
- Integration/risk/study: couples Sema record-layout expectations with ABI warning generation; comments identify the “preceding bit-field” note anchor.

## `sources/llvm-project/clang/test/Sema/mrtd.c`
- Purpose: validates `-mrtd` / `stdcall` interactions on i386, including redeclarations, variadic rejection, and function-pointer type identity.
- Key symbols: `nonvariadic*`, `variadic`, function pointers `a` through `d`, conditional expectations under `MRTD`.
- Integration/risk/study: this is calling-convention merging logic in Sema; note that variadics degrade `stdcall` support to warnings.

## `sources/llvm-project/clang/test/Sema/ms-annotation.c`
- Purpose: verifies target support and argument validation for `__annotation`.
- Key config: Windows/UEFI targets versus unsupported Linux target, `-fms-extensions`; acceptable arguments must be wide string constants.
- Integration/risk/study: builtin availability is target-gated, so the same source intentionally produces either semantic argument errors or “builtin not supported” errors.

## `sources/llvm-project/clang/test/Sema/ms-inline-asm-invalid-arch.c`
- Purpose: confirms MS-style inline asm is rejected on unsupported architectures.
- Key symbols: `__asm nop` under `powerpc64` with `-fasm-blocks`.
- Integration/risk/study: pure target-support gate for parser/Sema.

## `sources/llvm-project/clang/test/Sema/ms-inline-asm.c`
- Purpose: large regression suite for MS inline asm parsing on x86.
- Key symbols: asm blocks in `f`, `rdar15318432`, `t2`-`t12`; tests directives, expression parsing, symbol lookup, memory operands, naked-function restrictions, label scoping, and goto crossing.
- Integration/risk/study: highly parser-sensitive and label-scope-sensitive; valuable for studying Clang’s Intel/MS asm frontend rather than LLVM IR generation.

## `sources/llvm-project/clang/test/Sema/ms-keyword-system-header.c`
- Purpose: checks MS keyword compatibility suppression inside system headers.
- Key config: runs vary `-isystem` versus `-I`, `-DMS`, `-DNOT_SYSTEM`; includes `ms-keyword-system-header.h`.
- Integration/risk/study: exercises lexer/parser keywordization policy by header kind; `__uptr` is the key identifier/keyword conflict.

## `sources/llvm-project/clang/test/Sema/ms-wchar.c`
- Purpose: validates MS extension `__wchar_t` when ordinary `wchar_t` is unavailable.
- Key symbols: undeclared `wchar_t f(void)`, distinct-type redeclaration of `g`, invalid wide-string initialization of `__wchar_t[]`.
- Integration/risk/study: covers both name injection and type distinction; useful when studying Win32 compatibility without `-fwchar`.

## `sources/llvm-project/clang/test/Sema/ms_abi-sysv_abi.c`
- Purpose: checks `ms_abi` and `sysv_abi` attribute subject restrictions and incompatibility rules.
- Key symbols: variable misuses `var1`/`var2`, conflicting declarations `foo3`/`foo4`, and `bar`/`bar2`.
- Integration/risk/study: focuses on calling-convention type compatibility on x86_64 Linux; one comment notes an imperfect diagnostic spelling (“cdecl” instead of `sysv_abi`).

## `sources/llvm-project/clang/test/Sema/ms_bitfield_layout.c`
- Purpose: record-layout golden test for Microsoft bitfield ABI, with and without `#pragma pack(1)`.
- Key symbols/config: structs/unions `A`..`I1`, `-fdump-record-layouts`, `FileCheck`, final `int x[...]` to force instantiation.
- Integration/risk/study: ABI-critical; this is closer to binary-layout verification than ordinary Sema. Any layout engine change will need synchronized `CHECK` updates.

## `sources/llvm-project/clang/test/Sema/ms_class_layout.cpp`
- Purpose: comprehensive MS C++ class layout golden test including primary bases, virtual bases, vbtable/vftable pointers, vtordisp, and emitted LLVM types.
- Key symbols: classes `A`/`B`/`C`/`D`, structs `H`/`I`/`M`/`N`/`O`/`P`/`sd`/`EV`, plus `test1::C`.
- Integration/risk/study: this is ABI/layout infrastructure coverage, not ordinary semantics. It binds AST dump layout and LLVM type lowering together, so it is especially brittle but high-value.

## `sources/llvm-project/clang/test/Sema/ms_predefined_expr.cpp`
- Purpose: validates Microsoft predefined identifiers like `__FUNCTION__`, `__FUNCSIG__`, `__FUNCDNAME__`, and wide variants in constexpr, concatenation, array init, and encoding contexts.
- Key symbols: `ASSERT_EQ`, `ASSERT_EQ_TY`, tests `test_value`, `test_concat`, `test_wide_concat`, `test_encoding`, `test_udliteral`, and global-scope misuse cases.
- Integration/risk/study: mixes warning behavior, constant evaluation, literal concatenation typing, Unicode spelling, and new constant interpreter parity; diagnostics are intentionally exhaustive.

## `sources/llvm-project/clang/test/Sema/multi-dim-array.c`
- Purpose: checks parameter decay incompatibilities when passing multidimensional arrays to flat pointer parameters.
- Key symbols: `array_acceptor_case1`..`case5`, locals `mdarr`, `mdarr3d`, `mdarrz4d`, `mdsarr`.
- Integration/risk/study: good reference for C array-to-pointer decay boundaries: only the first dimension decays, so element type still matters.

## `sources/llvm-project/clang/test/Sema/negative-shift-wrapv.c`
- Purpose: verifies `-fwrapv` suppresses warning for shifting a negative signed constant.
- Key symbols/config: `-Wall -ffreestanding -fwrapv`, `i = -1 << 1;`, `expected-no-diagnostics`.
- Integration/risk/study: narrow warning-policy regression for signed-overflow assumptions.

## `sources/llvm-project/clang/test/Sema/neon-vector-types.c`
- Purpose: validates ARM NEON vector and polyvector type attributes, including `[[clang::...]]` spellings and invalid element/size cases.
- Key symbols: `neon_vector_type`, `neon_polyvector_type`, typedefs like `int32x2_t`, `poly8x16_t`.
- Integration/risk/study: combines attribute parsing, subject flexibility, and target vector size restrictions; useful foundation for ARM SIMD type support.

## `sources/llvm-project/clang/test/Sema/nested-redef.c`
- Purpose: tests nested tag redefinition diagnostics and scope handling for local structs.
- Key symbols: nested `struct X { struct X { } x; };`, local `struct G` cases, forward-declared `struct T`.
- Integration/risk/study: centered on tag namespace/scope rules; illustrates when inner tags create a new scope name and when they illegally redefine the enclosing tag.

## `sources/llvm-project/clang/test/Sema/no-builtin.cpp`
- Purpose: validates `no_builtin` attribute syntax, composition rules, subject restrictions, and “definitions only” policy.
- Key symbols: wildcard versus named forms, invalid builtin name, variable misuse, defaulted/deleted member functions, aliasing function.
- Integration/risk/study: important constraint is that bare `no_builtin` cannot compose with named forms, and declarations without definitions are rejected.

## `sources/llvm-project/clang/test/Sema/no-documentation-warn-tagdecl-specifier.c`
- Purpose: checks attachment of Doxygen `@return` comments around forward tag declarations versus actual function declarations.
- Key symbols: repeated struct/enum patterns `s`..`s8`, `e`..`e8`.
- Integration/risk/study: this is a documentation-comment attachment test rather than type semantics; useful for comment-to-decl association heuristics.

## `sources/llvm-project/clang/test/Sema/no-format-y2k-turnsoff-format.c`
- Purpose: verifies `-Wno-format-y2k` disables only Y2K-format warnings, not core `-Wformat` type checking.
- Key symbols: `foo` with `format(printf, 1, 2)`, mismatched call `foo("%s", a)`.
- Integration/risk/study: warning-group partitioning test.

## `sources/llvm-project/clang/test/Sema/no-warn-missing-prototype.c`
- Purpose: ensures entry-point functions like `main`, `efi_main`, and Windows-specific `wmain`/`WinMain`/`DllMain` are exempt from `-Wmissing-prototypes`.
- Key config: C, C++, and MS compatibility runs.
- Integration/risk/study: warning suppression is target/mode sensitive; this guards entry-point recognition logic.

## `sources/llvm-project/clang/test/Sema/no-warn-unused-const-variables.c`
- Purpose: confirms `-Wunused-const-variable` does not warn for a header-scope `static const` array in header mode.
- Key symbols: `static const int unused[] = { ... };`
- Integration/risk/study: warning-policy regression for headers and internal linkage constants.

## `sources/llvm-project/clang/test/Sema/no-warn-void-ptr-uneval.c`
- Purpose: ensures dereferencing `void *` inside unevaluated contexts like `sizeof` and `typeof` does not diagnose.
- Key symbols: `sizeof(*vp)`, `sizeof(*(vp))`, `void inner(typeof(*vp));`
- Integration/risk/study: tests semantic suppression in unevaluated contexts, including GNU89.

## `sources/llvm-project/clang/test/Sema/no_callconv.cpp`
- Purpose: validates target support for many calling conventions, especially PS4 rejections versus generic acceptance/warnings elsewhere.
- Key symbols: `__vectorcall`, `__regcall`, `ms_abi`, `swiftcall`, `preserve_*`, `stdcall`, `fastcall`, `thiscall`, plus conflicting `funcR`.
- Integration/risk/study: combines target gating with redeclaration compatibility; good map of which conventions are hard errors versus ignored/unsupported warnings.

## `sources/llvm-project/clang/test/Sema/no_profile_instrument_function-attribute.c`
- Purpose: checks presence and misuse diagnostics for `no_profile_instrument_function`.
- Key symbols: `__has_attribute`, parameter misuse on `no_profile1`, argument rejection on `no_profile2`, statement-position misuse in `no_profile3`.
- Integration/risk/study: attribute subject/arity/statement-placement regression.

## `sources/llvm-project/clang/test/Sema/no_stack_protector.c`
- Purpose: validates C23 attribute spellings and GNU attribute form for `no_stack_protector`.
- Key symbols: `[[gnu::no_stack_protector]]`, `[[clang::no_stack_protector]]`, variable misuse, bad-argument case.
- Integration/risk/study: small attribute-acceptance test across spelling variants.

## `sources/llvm-project/clang/test/Sema/no_stack_protector.cpp`
- Purpose: C++ counterpart confirming the C++11 attribute spellings compile cleanly.
- Key symbols: `test1`, `test2`.
- Integration/risk/study: no diagnostics expected; mostly language-mode coverage.

## `sources/llvm-project/clang/test/Sema/nocf_check_attr_not_allowed.c`
- Purpose: ensures `nocf_check` is ignored or rejected appropriately when CF protection is absent or unsupported for the target.
- Key config: PowerPC and ARM triples, with and without `-fcf-protection=branch`.
- Integration/risk/study: attribute is both target- and option-dependent; regex-based expectation allows either “unknown attribute” or “ignored; use -fcf-protection”.

## `sources/llvm-project/clang/test/Sema/noescape.c`
- Purpose: tests `noescape` as part of function type compatibility.
- Key symbols: plain and noescape-qualified function pointers, mixed-parameter functions `func_ne`/`func_en`, ternary expressions in `test0`.
- Integration/risk/study: demonstrates that `noescape` affects function-pointer assignability, not just optimization metadata.

## `sources/llvm-project/clang/test/Sema/non-null-warning.c`
- Purpose: checks nullability-specifier conflicts on redeclarations plus call-site/return-site warnings for `_Nonnull`.
- Key symbols: `foo*`, `ret_nonnull`, macro `SAFE_CALL`, and multi-line call to `foo4`.
- Integration/risk/study: mixes type-merging and flow-sensitive warning suppression in unevaluated/unreachable contexts.

## `sources/llvm-project/clang/test/Sema/nonnull.c`
- Purpose: extensive coverage for `nonnull` and `returns_nonnull` attributes, including parameter indexing, transparent unions, redeclarations, varargs, optimizer-facing comparisons, and bounds errors.
- Key symbols: `Class_init`, `baz*`, `vararg*`, `evil_nonnull_func`, `returns_nonnull_whee`, `gh176638_*`.
- Integration/risk/study: one of the central attribute-warning suites in Sema; it spans declaration validation, call diagnostics, null-comparison tautology warnings, and return-value contracts.

## `sources/llvm-project/clang/test/Sema/nullability-and-template-deduction.cpp`
- Purpose: verifies `_Nonnull` on template parameter types does not break template argument deduction through inheritance.
- Key symbols: `Base<T>`, `Derived<T>`, `foo(Base<T> *_Nonnull)`, `bar(Base<T> *)`.
- Integration/risk/study: targeted regression for nullability sugar surviving template matching.

## `sources/llvm-project/clang/test/Sema/nullability.c`
- Purpose: broad nullability type-system test for `_Nonnull`, `_Nullable`, `_Null_unspecified` across typedefs, arrays, function pointers, blocks, conversions, and conditional expressions.
- Key symbols: many typedef layers, `accepts_nonnull_*`, `returns_int_ptr`, `nullable_to_nonnull`, `arrays`, `arraysInBlocks`.
- Integration/risk/study: this is foundational for Clang’s nullability model. Important themes are sugar-preservation in diagnostics, placement rules on arrays, and implicit conversion warnings from nullable to nonnull.

## `sources/llvm-project/clang/test/Sema/nullptr-prec2x.c`
- Purpose: pre-C23 compatibility test around the reserved word `nullptr` and Clang’s extension keyword `__nullptr`.
- Key symbols: user identifier `int nullptr;`, failed `nullptr_t`, `_Static_assert` checks on `__nullptr`.
- Integration/risk/study: distinguishes keyword reservation warnings from actual type support by language mode.

## `sources/llvm-project/clang/test/Sema/nullptr.c`
- Purpose: full C2x `nullptr` semantics test covering conversions, comparisons, overloading, sentinels, formatting, and the legacy `__nullptr` spelling.
- Key symbols: `nullptr_t`, overload sets `o1`, `g`, `f1`, many `static_assert`s, function `sent`.
- Integration/risk/study: important for the new C null-pointer literal model; includes both type-system and constant-expression behavior.

## `sources/llvm-project/clang/test/Sema/nvptx-address-spaces.c`
- Purpose: checks pointer conversion rules between NVPTX/OpenCL address spaces and generic pointers.
- Key symbols: macros `_AS0`..`_AS999`, functions `p1`..`pc`, `r0`..`r2`.
- Integration/risk/study: ABI-/target-relevant pointer typing test; only some spaces are implicitly convertible, others require explicit casts or diagnose.

## `sources/llvm-project/clang/test/Sema/offsetof-64.c`
- Purpose: regression for huge-array handling in `__builtin_offsetof` on 64-bit targets.
- Key symbols: `Size = (1l << 58)`, `Chunk1`, `Chunk2`, `test1`, `test2`.
- Integration/risk/study: guards constant folding and large-type handling from crashes/overflow; `Chunk2` intentionally becomes invalid, and `offsetof` then ceases to be a constant expression.

## `sources/llvm-project/clang/test/Sema/offsetof-ucrt.c`
- Purpose: checks when `_CRT_USE_BUILTIN_OFFSETOF` is predefined and that `offsetof` resolves to `__builtin_offsetof` in MSVC-compatible modes.
- Key config: Win32 triple with and without `-fms-compatibility`.
- Integration/risk/study: small compatibility contract with UCRT headers; important because many Windows headers branch on this macro.

## `sources/llvm-project/clang/test/Sema/offsetof.c`
- Purpose: general `__builtin_offsetof` semantic suite: constant expressions, nested designators, incomplete types, bitfields, and side-effectful indices.
- Key symbols: macro `offsetof`, `external_sun3_core`, `sockaddr_un`, forward `struct incomplete`, `has_bitfields`, `Array`.
- Integration/risk/study: especially useful for learning what Clang permits in builtin-offsetof designators and how it diagnoses incomplete or bit-field targets.

## `sources/llvm-project/clang/test/Sema/outof-range-constant-compare.c`
- Purpose: validates `-Wtautological-constant-out-of-range-compare` for integers/shorts/enums compared against constants outside representable range.
- Key symbols: repeated comparisons of `a`, `s`, `l`, and enum `E` with `0x1234567812345678L`.
- Integration/risk/study: warning-quality and range-analysis regression; `long` on the selected target is the non-warning control case.

## `sources/llvm-project/clang/test/Sema/outof-range-enum-constant-compare.c`
- Purpose: similar range-warning coverage, but specialized for enums and target-dependent signedness of the underlying type.
- Key config: Linux `UNSIGNED` versus Win32 `SIGNED`, plus `SILENCE` runs with warning disabled.
- Integration/risk/study: good reference for how target ABI affects enum comparison warnings; PR35009 section documents cases that should not warn in C even when values fall outside enumerator set.

## `sources/llvm-project/clang/test/Sema/overflow-behavior-assignment-pedantic.c`
- Purpose: tests experimental overflow-behavior-qualified integer types and a pedantic assignment warning when behavior metadata is discarded.
- Key symbols/config: `__ob_wrap`, `__ob_trap`, `-fexperimental-overflow-behavior-types`, warning group `-Wimplicit-overflow-behavior-conversion-assignment-pedantic`.
- Integration/risk/study: narrow policy test: only wrap-to-plain unsigned assignment warns here.

## `sources/llvm-project/clang/test/Sema/overflow-behavior-function-boundary-default.c`
- Purpose: confirms no diagnostics are emitted by default when overflow-behavior-qualified integers cross ordinary function boundaries.
- Key symbols: `func_no_obt*`, locals `w` and `uw`.
- Integration/risk/study: complements the experimental feature by asserting warnings are opt-in.

## `sources/llvm-project/clang/test/Sema/overflow-behavior-keywords-off.c`
- Purpose: verifies `__ob_wrap` / `__ob_trap` are parsed but ignored when the experimental feature flag is absent.
- Key symbols: typedefs, variables, pointer qualifiers, params, struct member.
- Integration/risk/study: this is feature-gating behavior; the effective type should collapse back to plain `int`.

## `sources/llvm-project/clang/test/Sema/overflow-behavior-keywords.c`
- Purpose: validates the experimental overflow-behavior keywords when enabled: accepted placements, duplication, conflicts, typedef/struct usage, and non-integer rejection.
- Key symbols: `a`..`e`, attribute form `overflow_behavior(wrap)`, conflict examples, pointer/array/function-pointer uses, `wrap_int_t`, `trap_int_t`.
- Integration/risk/study: central syntax/typing test for the feature; watch especially the distinction between duplicate keyword warnings and conflicting behavior errors.

## `sources/llvm-project/clang/test/Sema/overload-arm-mve.c`
- Purpose: checks overload resolution involving MVE strict-polymorphism vector types under lax vector conversions.
- Key symbols: vector typedefs with `__clang_arm_mve_strict_polymorphism`, overload set `overload(...)`, IR `FileCheck` of selected mangled overloads.
- Integration/risk/study: combines Sema overload ranking and backend-visible function selection. The `ERROR_CHECK` block also validates attribute subject restrictions.

## `sources/llvm-project/clang/test/Sema/overloadable-complex.c`
- Purpose: exercises C `overloadable` resolution with real and complex floating types.
- Key symbols: overloaded `foo`, `promote_or_convert*`.
- Integration/risk/study: highlights that C99 complex-to-complex and scalar promotions interact with overload ranking; two ambiguous-call cases are the key regression points.

## `sources/llvm-project/clang/test/Sema/overloadable.c`
- Purpose: major coverage for the `overloadable` attribute in C: subject restrictions, redeclaration rules, function-pointer/address-taking behavior, enable_if interplay, prototype requirements, ambiguity, local-vs-global scope, and unmarked-overload extension rules.
- Key symbols: overload sets `f`, `accept_funcptr`, `promote`, `invalid`, `disabled`, `wg_foo`, `to_foo0`..`to_foo10`, `not_a_pointer`.
- Integration/risk/study: one of the densest Sema policy files here. It is the main map for Clang’s nonstandard C overloading model and its many edge conditions.

## `sources/llvm-project/clang/test/Sema/overloaded-func-transparent-union.c`
- Purpose: confirms `overloadable` works with transparent-union parameters.
- Key symbols: `Instance` transparent union, two `Class_Init` overloads.
- Integration/risk/study: small compatibility regression joining two Clang extensions.

## `sources/llvm-project/clang/test/Sema/overloaded-math-builtins.c`
- Purpose: validates type checking for overloaded math builtin `__builtin_fminf`.
- Key symbols: vector type `float4`, misuse cases with pointer/vector arguments and wrong result type.
- Integration/risk/study: focused builtin overload diagnostic coverage.

## `sources/llvm-project/clang/test/Sema/parentheses.c`
- Purpose: tests `-Wparentheses` diagnostics and parseable fix-its in C for assignment-in-condition, precedence between bitwise/relational, and ternary precedence.
- Key symbols: `if_assign`, `bitwise_rel`, `conditional_op`; `FileCheck` verifies emitted fix-it ranges.
- Integration/risk/study: diagnostic UX test more than semantic correctness; very brittle to wording and source-range changes.

## `sources/llvm-project/clang/test/Sema/parentheses.cpp`
- Purpose: C++ counterpart for precedence warnings, including overloaded operators and chained comparisons.
- Key symbols: `Stream`, `S`, `PR20735::X`, `consecutive_builtin_compare`.
- Integration/risk/study: extends the C warning suite into overloaded operator territory and unusual member-call expressions; also verifies fix-it placement.

## `sources/llvm-project/clang/test/Sema/pass-object-size.c`
- Purpose: validates `pass_object_size` / `pass_dynamic_object_size` attribute syntax, subject restrictions, overload compatibility, and the rule that function addresses cannot be taken when such hidden parameters exist.
- Key symbols: macros `PS`, overloaded `Overloaded*`, `NotOverloaded`, `IsOverloaded`, `TakeFn*`, `mismatch*`.
- Integration/risk/study: critical for fortified libc-style APIs; the “candidate address cannot be taken” notes are the central integration behavior.

## `sources/llvm-project/clang/test/Sema/patchable-function-entry-attr.c`
- Purpose: checks argument validation for `patchable_function_entry`.
- Key symbols: arity errors, non-string section argument, negative/non-ICE values, out-of-range second parameter.
- Integration/risk/study: pure attribute parser/semantic validation on AArch64.

## `sources/llvm-project/clang/test/Sema/patchable-function-entry-attr.cpp`
- Purpose: verifies C++11 attribute spelling `[[gnu::patchable_function_entry(0)]]` across many targets, especially unsupported AIX behavior.
- Key config: multiple triples with `verify=silence` and special `AIX` expectations.
- Integration/risk/study: target-support gate plus spelling support.

## `sources/llvm-project/clang/test/Sema/pid_t.c`
- Purpose: trivial compatibility check for platform-specific `pid_t` typedef width on Haiku versus Linux.
- Key symbols: conditional typedef, declaration `pid_t vfork(void);`
- Integration/risk/study: low-level type compatibility smoke test.

## `sources/llvm-project/clang/test/Sema/pointer-addition.c`
- Purpose: covers pointer arithmetic diagnostics on incomplete types, `void *`, function pointers, `_Atomic` pointers, and null-pointer-plus-integer GNU idioms.
- Key symbols: forward `struct S`, `_Atomic(S*) e`, function pointer `d`, casted `intptr_t i`.
- Integration/risk/study: useful for distinguishing hard errors, GNU-extension warnings, and UB warnings in pointer arithmetic.

## `sources/llvm-project/clang/test/Sema/pointer-conversion.c`
- Purpose: checks nested-qualifier discard warnings in pointer conversions.
- Key symbols: `char const ** c2 = &c;`, `dchar *** c3 = &c2;`, `char ** c5 = &c4;`.
- Integration/risk/study: concise regression for “discards qualifiers in nested pointer types” diagnostics.

## `sources/llvm-project/clang/test/Sema/pointer-subtract-compat.c`
- Purpose: validates pointer subtraction between compatible pointer types and warns on function-pointer subtraction as a GNU extension.
- Key symbols: `a(char* a, rchar* b)`, `f0(void (*fp)(void))`.
- Integration/risk/study: small compatibility/extension boundary test.

## `sources/llvm-project/clang/test/Sema/pointer-subtraction.c`
- Purpose: tests warnings for subtracting null pointers in C, including suppression in system headers unless `-Wsystem-headers`.
- Key symbols: `SYSTEM_MACRO(f)` from included header `pointer-subtraction.h`.
- Integration/risk/study: warning policy differs from C++ here: C treats even null-null subtraction as UB warning.

## `sources/llvm-project/clang/test/Sema/pointer-subtraction.cpp`
- Purpose: C++ version of null-pointer subtraction warnings.
- Key difference: null-null subtraction is valid in C++, while mixed null/non-null subtraction only “may” have UB.
- Integration/risk/study: good paired study with the C file to understand language-mode divergence.

## `sources/llvm-project/clang/test/Sema/pr25786.c`
- Purpose: regression for `regparm` plus `stdcall` handling differences across x86_64 vs i686 Linux.
- Key symbols: function pointer `pf`, function `foo`.
- Integration/risk/study: target ABI support test; on x86_64 `stdcall` warns unsupported, on i686 it is accepted.

## `sources/llvm-project/clang/test/Sema/pr30306.cpp`
- Purpose: IR regression ensuring temporaries used in VLA bounds from class conversions are constructed, passed, and destroyed correctly.
- Key symbols: `struct A`, `int f(const A&)`, template `g`, `FileCheck` on ctor/call/dtor order.
- Integration/risk/study: crosses Sema and codegen lifetime management; important because VLA bound expressions can hide temporary lifetime bugs.

## `sources/llvm-project/clang/test/Sema/pr30372.c`
- Purpose: parser regression for MS inline asm label handling after an earlier lookup error path.
- Key symbols: asm block with forward jump to `location:` label.
- Integration/risk/study: no diagnostics expected; protects lexer/parser state restoration.

## `sources/llvm-project/clang/test/Sema/pr32985.c`
- Purpose: regression around duplicate `const` diagnostics in GNU89, especially through typedefs and `typeof`.
- Key symbols: `typedef const int t; const t c_i;`, `const typeof(c_i2) c_i3;`
- Integration/risk/study: exact warning presence depends on `-pedantic`; comments use `FileCheck` rather than `-verify`.

## `sources/llvm-project/clang/test/Sema/pr9812.c`
- Purpose: checks invalid `signed` qualification of `_Bool` and typedef’d `bool`.
- Key symbols: macro `#define bool _Bool`, later `typedef int bool;`, declarations `bool signed;`, `_Bool signed;`.
- Integration/risk/study: parser/type-specifier validation with accompanying “declaration does not declare anything” warning.

## `sources/llvm-project/clang/test/Sema/pragma-align-mac68k-unsupported.c`
- Purpose: verifies `#pragma options align=mac68k` is rejected on unsupported targets.
- Key config: x86_64 Darwin and i386 Linux.
- Integration/risk/study: target gating for legacy Apple alignment mode.

## `sources/llvm-project/clang/test/Sema/pragma-align-mac68k.c`
- Purpose: validates actual mac68k alignment/layout behavior on supported i386 Darwin.
- Key symbols: many structs `s1`..`s12`, vector typedefs `v2f_t`/`v4f_t`, negative-array static assertions using `offsetof`, `sizeof`, `__alignof`.
- Integration/risk/study: ABI/layout test for an unusual pragma mode; also covers zero-width bitfields and local pragma scopes.

## `sources/llvm-project/clang/test/Sema/pragma-align-no-header-change-warning.c`
- Purpose: checks that including a header under `-Wpragma-pack` produces no false warning when alignment state is not changed unexpectedly.
- Key dependency: included `pragma-align-no-header-change-warning.h`.
- Integration/risk/study: diagnostic false-positive guard around header pragma tracking.

## `sources/llvm-project/clang/test/Sema/pragma-align-packed.c`
- Purpose: verifies interactions among `#pragma pack`, `#pragma options align=packed`, and explicit `aligned` fields.
- Key symbols: structs `s0`..`s3_1`, size assertions.
- Integration/risk/study: ABI/layout behavior under mixed packing directives; explicit field alignment may or may not dominate overall packing depending on form.

## `sources/llvm-project/clang/test/Sema/pragma-arc-cf-code-audited.c`
- Purpose: tests pragma state machine for `#pragma clang arc_cf_code_audited`.
- Key symbols: malformed `foo` token, repeated `begin`/`end`, include of `Inputs/pragma-arc-cf-code-audited.h`.
- Integration/risk/study: this is about pragma nesting discipline across file boundaries; include-inside-pragma is explicitly forbidden.

## `sources/llvm-project/clang/test/Sema/pragma-attribute-namespace.c`
- Purpose: validates namespace-qualified `#pragma clang attribute` push/pop behavior and stack matching.
- Key symbols: named namespaces `MyNamespace`, `MyOtherNamespace`, `Merp`, `Misc`.
- Integration/risk/study: focuses on pragma stack bookkeeping and namespace syntax, not attribute semantics beyond triggered `annotate` errors.

## `sources/llvm-project/clang/test/Sema/pragma-attribute-strict-subjects.c`
- Purpose: extensive validation of `#pragma clang attribute` subject matcher logic, including redundancy, contradiction, strict-subject-set enforcement, and language-mode-specific subjects.
- Key symbols: many `push` directives using `apply_to = any(...)`, attributes `annotate`, `abi_tag`, `objc_subclassing_restricted`.
- Integration/risk/study: this is the main semantic test for attribute subject matchers; valuable if studying how pragma-applied attributes are filtered before attachment.
