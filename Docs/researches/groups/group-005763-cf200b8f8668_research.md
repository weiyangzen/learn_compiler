## `sources/llvm-project/clang/test/CodeGen/catch-pointer-overflow.c`
- Purpose: exercises Clang IR generation for `-fsanitize=pointer-overflow` on pointer arithmetic in both C and C++ modes, with plain, recover, norecover, and trap configurations.
- Important symbols/configuration: `RUN:` lines drive `%clang_cc1` plus `FileCheck`; functions `add_unsigned`, `sub_unsigned`, `add_signed`, `sub_signed`, `postinc`, `postdec`, `preinc`, `predec` cover positive/negative offsets and increment/decrement forms; `#line` directives force stable source locations for UBSan descriptor globals like `@[[LINE_100]]`.
- Dependencies/integration: depends on LLVM IR ops such as `getelementptr`, `ptrtoint`, `llvm.smul.with.overflow.i64`, `llvm.ubsantrap`, and UBSan entry points `__ubsan_handle_pointer_overflow{,_abort}`; verifies Clang emits the right nullness and overflow predicates before branching to handlers.
- Risks/study notes: the test is intentionally brittle to IR shape and operand ordering; signed and unsigned cases use different monotonicity checks (`uge`/`ule` vs sign-sensitive `select`), which is the main behavior to study here.

## `sources/llvm-project/clang/test/CodeGen/catch-undef-behavior.c`
- Purpose: broad UBSan codegen coverage test for many undefined-behavior checks in one file: alignment, null/type mismatch, object-size, shifts, signed overflow, VLA bounds, float casts, divide-by-zero, invalid `_Bool`, and nonnull attributes.
- Important symbols/configuration: `RUN:` lines compare normal UBSan, trap mode, and a signed-overflow-only mode; globals like `@[[LINE_100]]`, `@[[INT]]`, `@[[STRUCT_S]]`, `@[[FP16]]`, `@[[SCHAR]]`, `@[[PLONG]]` validate emitted diagnostic metadata.
- Dependencies/integration: checks Clang’s lowering to `llvm.objectsize`, `llvm.memcpy*`, `llvm.memmove*`, `llvm.ubsantrap`, and multiple UBSan handlers such as `__ubsan_handle_type_mismatch_v1`, `__ubsan_handle_shift_out_of_bounds`, `__ubsan_handle_add_overflow`, `__ubsan_handle_float_cast_overflow`, `__ubsan_handle_nonnull_arg`, and `__ubsan_handle_nonnull_return`.
- Risks/study notes: this is a high-surface regression test, so exact IR control flow and branch weights matter; notable carve-outs are the address-space pointer case (no UBSan) and comments documenting current non-UB `return` behavior in C.

## `sources/llvm-project/clang/test/CodeGen/cf-runtime-abi.c`
- Purpose: verifies how `__builtin___CFStringMakeConstantString` is lowered under different `-fcf-runtime-abi` settings and targets.
- Important symbols/configuration: covers default/`objc`/`standalone` plus `swift`, `swift-5.0`, `swift-4.2`, `swift-4.1`; checks the emitted `_unnamed_cfstring_` initializer and the referenced runtime class symbols.
- Dependencies/integration: ties Clang frontend option parsing to ABI-specific layout of `%struct.__NSConstantString_tag`, including pointer-width-sensitive fields and platform-specific Swift mangled names (`SwiftFoundation` vs `Foundation`).
- Risks/study notes: the test is ABI-fragile by design; the main things to compare are class reference symbol spelling, the second header field (`1` vs `5`), and 32-bit vs 64-bit length field sizing/alignment.

## `sources/llvm-project/clang/test/CodeGen/cfguard-mechanism.c`
- Purpose: checks module metadata emitted for Windows Control Flow Guard mechanism selection.
- Important symbols/configuration: `-fwin-cfg-mechanism=automatic|dispatch|check`; the file only defines `void f(void) {}` and inspects module flags.
- Dependencies/integration: validates that Clang adds or omits the `"cfguard-mechanism"` module flag, with `i32 1` for `check`, `i32 2` for `dispatch`, and nothing for `automatic`.
- Risks/study notes: small but ABI-relevant; this is purely module-level codegen state, not function body instrumentation.

## `sources/llvm-project/clang/test/CodeGen/cfguardtable.c`
- Purpose: verifies several Windows-related module flags emitted from frontend switches.
- Important symbols/configuration: `-cfguard-no-checks`, `-cfguard`, `-ehcontguard`, and `-fms-kernel`; checks only module metadata.
- Dependencies/integration: ensures Clang propagates these options into LLVM module flags `"cfguard"`, `"ehcontguard"`, and `"ms-kernel"` with expected integer values.
- Risks/study notes: this is flag plumbing, so failures usually indicate option-to-IR metadata regressions rather than semantic bugs in function lowering.

## `sources/llvm-project/clang/test/CodeGen/cfi-check-attrs.c`
- Purpose: tests attributes on the generated cross-DSO CFI entrypoint `__cfi_check`.
- Important symbols/configuration: target is `arm-unknown-linux` with `-funwind-tables=1 -fsanitize-cfi-cross-dso`.
- Dependencies/integration: verifies that generated `__cfi_check` is `weak` and gets `uwtable(sync)` in its attribute set, connecting unwind-table settings to sanitizer helper emission.
- Risks/study notes: narrow regression test; attribute propagation on synthesized functions is the only subject.

## `sources/llvm-project/clang/test/CodeGen/cfi-check-fail-attrs.c`
- Purpose: checks target feature propagation onto synthesized `__cfi_check_fail`.
- Important symbols/configuration: `aarch64-unknown-linux`, `-fsanitize-cfi-cross-dso`, and `-target-feature +reserve-x18`.
- Dependencies/integration: ensures generated `weak_odr hidden void @__cfi_check_fail` carries `"target-features"="+reserve-x18"`.
- Risks/study notes: important for AArch64 platforms where reserved registers are ABI-sensitive; the test is about emitted helper attributes, not call-site behavior.

## `sources/llvm-project/clang/test/CodeGen/cfi-check-fail-nomerge.c`
- Purpose: compares merged vs non-merged CFI failure paths under optimization for multiple CFI sanitizers.
- Important symbols/configuration: uses `-fsanitize=cfi-icall,cfi-nvcall,cfi-vcall,cfi-unrelated-cast,cfi-derived-cast`, traps for some kinds, and optional `-fsanitize-merge`; comments note `clang_cc1` defaults differ from the driver.
- Dependencies/integration: checks `caller`, synthesized `__cfi_check_fail`, and `__cfi_check` bodies, especially whether trap blocks are shared or duplicated and whether `nomerge` appears on noreturn trap calls.
- Risks/study notes: this is a structural IR test, heavily dependent on O3 simplification; the key study point is how merge mode changes CFG shape and helper call attributes without changing the high-level decision table over failure kinds.

## `sources/llvm-project/clang/test/CodeGen/cfi-check-fail.c`
- Purpose: baseline O0 test for generated `__cfi_check_fail` and `__cfi_check` when several cross-DSO CFI sanitizers are enabled with mixed trap/recover behavior.
- Important symbols/configuration: `cfi-icall`, `cfi-nvcall`, `cfi-vcall`, `cfi-unrelated-cast`, `cfi-derived-cast`; trap for some kinds, recover for others.
- Dependencies/integration: verifies the kind-dispatch sequence inside `__cfi_check_fail`, including `llvm.type.test` against `"all-vtables"`, `llvm.ubsantrap`, and `__ubsan_handle_cfi_check_fail{,_abort}`.
- Risks/study notes: because it is O0, the test exposes the unoptimized alloca/load structure and is useful as the readable reference before comparing against the merged O3 variants.

## `sources/llvm-project/clang/test/CodeGen/cfi-check-fail2-nomerge.c`
- Purpose: tests `__cfi_check_fail` generation when only `cfi-vcall` is enabled, with and without merge mode at O3.
- Important symbols/configuration: only `-fsanitize=cfi-vcall`, plus optional `-fsanitize-merge=cfi-vcall`.
- Dependencies/integration: validates that only kind `0` routes to `__ubsan_handle_cfi_check_fail_abort`; all other kinds trap immediately, and optimized `caller` has no extra CFI check because only vcall sanitizer is active.
- Risks/study notes: useful for isolating the reduced failure matrix; the absence of icall instrumentation in `caller` is intentional and central to the test.

## `sources/llvm-project/clang/test/CodeGen/cfi-check-fail2.c`
- Purpose: O0 counterpart of the previous test for `cfi-vcall`-only mode, plus an ignorelist regression check.
- Important symbols/configuration: second `RUN:` creates a temporary ignorelist `src:*` and verifies generated helpers are unchanged.
- Dependencies/integration: same helper structure as above, but in unoptimized IR with allocas and explicit branches; confirms ignorelists do not suppress synthesized cross-DSO CFI runtime entrypoints.
- Risks/study notes: the ignorelist note is the main integration insight; this file exists to prevent accidental frontend filtering of mandatory ABI/runtime support code.

## `sources/llvm-project/clang/test/CodeGen/cfi-icall-canonical-jump-tables.c`
- Purpose: verifies canonical jump table metadata/attributes for indirect-call CFI.
- Important symbols/configuration: compares plain cross-DSO `cfi-icall` against `-fsanitize-cfi-canonical-jump-tables`; also uses per-function `__attribute__((cfi_canonical_jump_table))`.
- Dependencies/integration: checks whether declaration `ext` retains `!type` metadata or becomes plain, whether function `g` gets `"cfi-canonical-jump-table"` attribute, and whether module flag `"CFI Canonical Jump Tables"` is `0` or `1`.
- Risks/study notes: the split between global mode and per-function attribute is the point; this is metadata/ABI surface, not runtime handler logic.

## `sources/llvm-project/clang/test/CodeGen/cfi-icall-cross-dso.c`
- Purpose: tests cross-DSO indirect-call CFI for both Itanium and MSVC mangling schemes, including diagnostic and trap paths.
- Important symbols/configuration: `-O1 -fno-inline -fsanitize=cfi-icall -fsanitize-cfi-cross-dso -fsanitize-cfi-canonical-jump-tables`; separate runs for Linux and Windows, with and without trap mode.
- Dependencies/integration: checks `llvm.type.test` metadata strings/hashes, `__cfi_slowpath` vs `__cfi_slowpath_diag`, emitted source/type diagnostic globals, function `!type` metadata on definitions, and module flag `!"Cross-DSO CFI"`.
- Risks/study notes: the important comparison is mangling-dependent type identity (`_ZTS...` vs `?6AX...`) and how declarations like `h()` do not get extra type entries while address-returning helpers `g1`/`h1` preserve the ABI metadata.

## `sources/llvm-project/clang/test/CodeGen/cfi-icall-cross-dso2.c`
- Purpose: regression test ensuring cross-DSO `cfi-icall` handles non-`FunctionDecl` definitions without crashing.
- Important symbols/configuration: function `f`, global `pf = f`, and a block literal global `g`.
- Dependencies/integration: checks that `f` still gets `!type` metadata and that the block literal path does not break metadata emission.
- Risks/study notes: very small test; the block literal is the edge case.

## `sources/llvm-project/clang/test/CodeGen/cfi-icall-generalize.c`
- Purpose: validates pointer-type generalization for indirect-call CFI.
- Important symbols/configuration: compares plain `cfi-icall` trap mode against `-fsanitize-cfi-icall-generalize-pointers`; functions `f`, `g`, and `uni`, plus a `transparent_union`.
- Dependencies/integration: checks both function definition `!type` metadata and call-site `llvm.type.test` metadata strings, showing conversion from concrete pointer spellings to generalized `Pv`/`PKv` encodings.
- Risks/study notes: the study point is how type identity becomes less specific for cross-language compatibility; transparent unions participate in the generalized signature as well.

## `sources/llvm-project/clang/test/CodeGen/cfi-icall-normalize.c`
- Purpose: verifies experimental integer normalization in CFI type metadata for many scalar function signatures.
- Important symbols/configuration: `-fsanitize-cfi-icall -fsanitize-trap=cfi-icall -fsanitize-cfi-icall-experimental-normalize-integers`; `foo0` through `foo23` enumerate signed/unsigned integer widths and arities.
- Dependencies/integration: checks emitted `!type` metadata strings such as `u2i8`, `u3i32`, `u3u64`, etc., all with `.normalized` suffixes.
- Risks/study notes: this file is effectively a type-encoding matrix; regressions here usually mean canonicalization changes that can break cross-language or cross-frontend CFI interoperability.

## `sources/llvm-project/clang/test/CodeGen/cfi-icall-normalize2.c`
- Purpose: validates normalized integer metadata not only on function definitions but on function-pointer parameters and indirect call sites.
- Important symbols/configuration: functions `foo`, `bar`, `baz`, and `uni`; same experimental normalization flag as above.
- Dependencies/integration: checks enclosing function `!type` metadata plus `llvm.type.test` against normalized encodings for function-pointer parameter types, including a transparent union case.
- Risks/study notes: complements the previous file by covering higher-order function signatures rather than simple direct definitions.

## `sources/llvm-project/clang/test/CodeGen/cfi-icall-trap-recover-runtime.c`
- Purpose: compares runtime lowering for `cfi-icall` under trap, abort, recover, minimal runtime, and preserve-all-regs minimal runtime modes.
- Important symbols/configuration: all runs use `-flto -fvisibility=hidden -fwhole-program-vtables`; function `g` performs an indirect call through `f`/`xf`.
- Dependencies/integration: checks `llvm.type.test`, branch to either `llvm.ubsantrap`, `__ubsan_handle_cfi_check_fail{,_abort}`, minimal handlers `__ubsan_handle_cfi_check_fail_minimal{,_abort}`, or `preserve_allcc` preserve handler, plus emitted `!type` metadata and branch weights.
- Risks/study notes: this is a good map of runtime selection policy; the call-site CFG stays similar while only the failure edge and handler ABI change.

## `sources/llvm-project/clang/test/CodeGen/cfi-icall-va-list.c`
- Purpose: ensures `__builtin_va_list` participates correctly in indirect-call CFI type metadata on AArch64.
- Important symbols/configuration: single function `f(__builtin_va_list l)`.
- Dependencies/integration: checks both specific and generalized `!type` metadata strings for `St9__va_list`.
- Risks/study notes: narrow ABI-encoding test; useful because `va_list` is target-specific and easy to mis-encode.

## `sources/llvm-project/clang/test/CodeGen/cfi-icall-with-abi-tag.cpp`
- Purpose: regression test for CFI indirect-call handling in the presence of C++20 templates, lambdas, and an `__abi_tag__`-annotated type.
- Important symbols/configuration: `transform_view` carries `__attribute__((__abi_tag__("v1")))`; `Call::GenerateCode` instantiates layered templates/ranges.
- Dependencies/integration: no `FileCheck` patterns beyond successful assembly emission; the test exists to ensure codegen survives this mangling-heavy path.
- Risks/study notes: since there are no explicit checks, failures are expected to be crashes or malformed IR/assembly rather than semantic mismatches.

## `sources/llvm-project/clang/test/CodeGen/cfi-icall.c`
- Purpose: baseline indirect-call CFI metadata test for unprototyped C functions on Itanium and MSVC ABIs.
- Important symbols/configuration: functions `f`, `g`, declaration `xf`; trap mode only.
- Dependencies/integration: checks definition and declaration `!type` metadata, indirect-call `llvm.type.test`, and ABI-specific mangled type strings with generalized variants.
- Risks/study notes: this is the simplest reference for `cfi-icall` metadata emission before adding cross-DSO or normalization options.

## `sources/llvm-project/clang/test/CodeGen/cfi-salt.c`
- Purpose: tests KCFI type hashing with and without `cfi_salt`, including GNU and C++11 attribute spellings.
- Important symbols/configuration: `__cfi_salt("pepper")`, empty salt, address-taken vs non-address-taken declarations, typed function pointers, struct member pointers, and optional `-fpatchable-function-entry-offset=3`.
- Dependencies/integration: checks `!kcfi_type` metadata on definitions/declarations, `"kcfi"` operand bundle hashes on indirect calls, emitted module asm for `__kcfi_typeid_*`, and module flags `!"kcfi"` / `!"kcfi-offset"`.
- Risks/study notes: the empty-salt case intentionally aliases unsalted hashes; address-taken status controls whether declarations get exported `__kcfi_typeid` symbols.

## `sources/llvm-project/clang/test/CodeGen/cfi-unchecked-callee-attribute-member-function.cpp`
- Purpose: verifies that `cfi_unchecked_callee` suppresses member-function CFI checks for both virtual and nonvirtual member pointers.
- Important symbols/configuration: `MemberFuncCall` uses normal member pointer type; `MemberFuncCallNoCFI` uses `void (CFI_UNCHECKED_CALLEE A::*p)()`.
- Dependencies/integration: checked version emits `llvm.type.test` on vtable slot or nonvirtual function pointer and branches to CFI failure; unchecked version omits those tests but preserves normal member-pointer ABI lowering.
- Risks/study notes: this is specifically about stripping CFI validation while leaving Itanium member-pointer mechanics intact.

## `sources/llvm-project/clang/test/CodeGen/cfi-unchecked-callee-attribute.cpp`
- Purpose: tests propagation of `cfi_unchecked_callee` through globals, constexprs, casts, arrays, function arguments, and member-function pointers.
- Important symbols/configuration: unchecked free function `unchecked`, struct `A` with unchecked methods, and globals initialized from unchecked references.
- Dependencies/integration: checks that stored references use `no_cfi` wrappers, checked call paths still test loaded function pointers, and unchecked call paths invoke directly without `llvm.type.test`.
- Risks/study notes: explicit casts only silence warnings; they do not restore checked jump-table references. This file is mostly about representation of unchecked symbols in IR.

## `sources/llvm-project/clang/test/CodeGen/cfi-unrelated-cast.cpp`
- Purpose: ensures STL-style allocator `allocate` member functions are exempt from `cfi-unrelated-cast` checks.
- Important symbols/configuration: template `myalloc<T>` with two `allocate` overloads and one control method `differentName`.
- Dependencies/integration: `allocate` overloads should not emit `llvm.type.test`, while `differentName` should.
- Risks/study notes: this is a targeted false-positive suppression test; the method name pattern is the visible discriminator here.

## `sources/llvm-project/clang/test/CodeGen/cfstring-elf-cfbuild-x86_64.c`
- Purpose: checks ELF lowering of constant CFStrings and the external/defined form of `__CFConstantStringClassReference` under CF-building and non-CF-building modes.
- Important symbols/configuration: macros `CF_BUILDING_CF`, `DECL`, `DEFN`, `EXTERN`; target `x86_64-elf`.
- Dependencies/integration: validates whether `__CFConstantStringClassReference` is emitted as external `[0 x i32]`, a defined `[32 x i64]`, or a fallback `[1 x i64]`, and that the string literal lives in `.rodata`.
- Risks/study notes: this is target-ABI-sensitive; array element types and alignments differ depending on whether the reference is being declared or synthesized.

## `sources/llvm-project/clang/test/CodeGen/cfstring-elf-sections-x86_64.c`
- Purpose: verifies ELF assembly section placement for narrow and UTF-16-backed CFString payloads.
- Important symbols/configuration: two constant CFStrings, one ASCII and one with UTF-8 bytes that lower to UTF-16 data.
- Dependencies/integration: checks `.rodata` mergeable string sections with different element sizes (`1` vs `2`) and the emitted `.asciz` / `.short` sequences.
- Risks/study notes: section flags and uniqueness suffixes are the main ABI output here, not the CFString object header.

## `sources/llvm-project/clang/test/CodeGen/cfstring-windows.c`
- Purpose: Windows counterpart of the CFString class-reference emission test, including `dllexport`/`dllimport` combinations.
- Important symbols/configuration: macros `CF_BUILDING_CF`, `DECL`, `DEFN`, `EXTERN`, `EXTERN_DLLIMPORT`, `DLLIMPORT`; target `thumbv7-windows -fdeclspec`.
- Dependencies/integration: checks whether `@__CFConstantStringClassReference` is external/imported or local/exported with the right storage class attributes.
- Risks/study notes: this is mainly linkage decoration verification; Windows import/export semantics alter the global declaration more than the CFString object itself.

## `sources/llvm-project/clang/test/CodeGen/cfstring.c`
- Purpose: verifies Mach-O constant CFString backing-store emission, especially under `-fwritable-strings`.
- Important symbols/configuration: uses `CFSTR` macro around `__builtin___CFStringMakeConstantString`; tests local use, global initialization, and a function-local static.
- Dependencies/integration: checks that backing C strings remain constant in `__TEXT,__cstring,cstring_literals` even when writable strings are enabled.
- Risks/study notes: narrow regression test for string storage class, not CFString header layout.

## `sources/llvm-project/clang/test/CodeGen/cfstring2.c`
- Purpose: smoke test that CFString builtin codegen works on supported targets.
- Important symbols/configuration: simple typedef, `CFSTR` macro, one local use and one global initializer; explicitly unsupported on z/OS and AIX.
- Dependencies/integration: only emits LLVM IR to `%t`; there are no `FileCheck` assertions.
- Risks/study notes: mainly guards against crashes/regressions in generic CFString lowering.

## `sources/llvm-project/clang/test/CodeGen/cfstring3.c`
- Purpose: cross-format CFString layout and section-placement test for COFF, ELF, and Mach-O, both IR and assembly.
- Important symbols/configuration: two constants (`one`, `two`) covering ASCII and UTF-16 backing stores; multiple target triples and `-S` assembly runs.
- Dependencies/integration: checks string literal sections, `%struct.__NSConstantString_tag` field layout, section names (`cfstring`, `.rodata`, `__DATA,__cfstring`), length encoding width, and alignment differences across 32/64-bit targets.
- Risks/study notes: a compact ABI matrix; useful when changing CFString lowering because it exposes both IR object layout and final assembler section directives.

## `sources/llvm-project/clang/test/CodeGen/char-literal.c`
- Purpose: tests codegen for character and wide/Unicode character literals in C and C++11.
- Important symbols/configuration: compares C vs `-std=c++11`; covers multichar literals, truncation behavior, `wchar_t`, `char16_t`, and `char32_t`, including BMP and non-BMP code points.
- Dependencies/integration: validates constant folding into stores of the expected integer widths/values.
- Risks/study notes: multichar literal semantics are implementation-defined territory; this file documents Clang’s emitted constants rather than language portability.

## `sources/llvm-project/clang/test/CodeGen/check-regcall4-moduleflag.c`
- Purpose: verifies emission of the `RegCallv4` module flag.
- Important symbols/configuration: compares default codegen vs `-regcall4`.
- Dependencies/integration: checks that `"RegCallv4", i32 1` appears only when enabled.
- Risks/study notes: pure module metadata plumbing.

## `sources/llvm-project/clang/test/CodeGen/clang-sections-attribute.c`
- Purpose: tests precedence between explicit `__attribute__((section))` and `#pragma clang section`.
- Important symbols/configuration: covers text, rodata, data, and bss, with both external and internal symbols.
- Dependencies/integration: checks final IR section strings on globals and functions, proving the explicit attribute overrides the ambient pragma.
- Risks/study notes: also asserts there is no extra attribute group noise; this is valuable because section assignment affects linker-visible ABI.

## `sources/llvm-project/clang/test/CodeGen/cleanup-destslot-simple.c`
- Purpose: ensures lifetime markers do not trigger cleanup-dest-slot exception machinery in a simple no-destructor case, and contrasts O1/O0/MSan/KMSan output.
- Important symbols/configuration: function `test` with local `x`, volatile pointer `p`, and several `RUN:` variants.
- Dependencies/integration: checks `llvm.lifetime.start/end`, debug info, and sanitizer-specific shadow/origin instrumentation; explicitly notes that lifetime markers are not destructors.
- Risks/study notes: this is a code-shape test across optimization/sanitizer modes; good reference for how MSan/KMSan wrap otherwise simple loads/stores.

## `sources/llvm-project/clang/test/CodeGen/cleanup-stack.c`
- Purpose: tests that `cleanup` attributes execute in nested-scope stack order and can be optimized away to a constant result.
- Important symbols/configuration: `struct s0`, cleanup function `f0`, and `f1` with nested scoped variables `x`/`y`.
- Dependencies/integration: final `FileCheck` expects `ret i32 9`, meaning the optimizer fully evaluated cleanup side effects.
- Risks/study notes: concise demonstration that cleanup attribute semantics are visible to optimization and stack unwinding order matters.

## `sources/llvm-project/clang/test/CodeGen/clear_cache.c`
- Purpose: verifies frontend lowering of `__builtin___clear_cache`.
- Important symbols/configuration: global `buffer[32]`; `main` calls the builtin over `[buffer, buffer+32)`.
- Dependencies/integration: checks direct lowering to `@llvm.clear_cache.p0`.
- Risks/study notes: backend-specific expansion is deliberately out of scope; this file only guards the frontend intrinsic mapping.

## `sources/llvm-project/clang/test/CodeGen/clspv_libclc_builtin.c`
- Purpose: tests emission of the `clspv_libclc_builtin` marker.
- Important symbols/configuration: single function `foo` with `__attribute__((clspv_libclc_builtin))`, target `spir`.
- Dependencies/integration: checks the function gets `!clspv_libclc_builtin` metadata.
- Risks/study notes: tiny metadata-plumbing test relevant to SPIR/Clspv toolchains.

## `sources/llvm-project/clang/test/CodeGen/cmse-clear-arg.c`
- Purpose: validates CMSE nonsecure-call argument scrubbing for aggregates with padding/bitfields under little-endian, big-endian, softfp, and hardfp modes.
- Important symbols/configuration: many structs/unions (`T0`, `T8`, `T15`, `T16`, `T18`, `T19`, `T20`) plus `__attribute__((cmse_nonsecure_call))` function pointers; comments document expected masks.
- Dependencies/integration: checks generated `and` masks and construction of aggregate register payloads (`insertvalue [N x i32/i64]`) before indirect calls, with ABI-specific call conventions for FP aggregates.
- Risks/study notes: ABI-heavy and endian-sensitive; this is about clearing non-addressable padding bits before crossing a security boundary.

## `sources/llvm-project/clang/test/CodeGen/cmse-clear-return.c`
- Purpose: CMSE companion test for nonsecure-entry return-value scrubbing.
- Important symbols/configuration: many aggregate return types (`T0`..`T17`, `T21`) and `__attribute__((cmse_nonsecure_entry))`; comments encode masks for LE/BE and optimized/unoptimized expectations.
- Dependencies/integration: checks return-value masking, special optimized `i24` loads for 3-byte packed objects, and ABI differences for float aggregates under soft/hard float.
- Risks/study notes: another security-boundary ABI test; the file is useful as a catalog of how Clang sanitizes return registers to avoid leaking padding bits.

## `sources/llvm-project/clang/test/CodeGen/code-coverage-filter.c`
- Purpose: tests gcov-style coverage filtering and exclusion by source-file regex.
- Important symbols/configuration: multiple `RUN:` lines vary `-fprofile-filter-files` and `-fprofile-exclude-files`; includes two header files that define `test1`/`test2`.
- Dependencies/integration: checks presence or absence of `__llvm_gcov_ctr` increments in functions originating from the main `.c` file vs included headers.
- Risks/study notes: order and interaction of filter/exclude patterns matter; this is a source-location classification test rather than a runtime coverage-format test.

## `sources/llvm-project/clang/test/CodeGen/code-coverage-tsan.c`
- Purpose: verifies that coverage counters are emitted as atomic updates when `-fprofile-update=atomic` is enabled.
- Important symbols/configuration: function `foo` mutates `_Atomic(int) cnt`.
- Dependencies/integration: checks coverage counter updates use `atomicrmw` operations, aligning gcov instrumentation with concurrent-safe profiling requirements.
- Risks/study notes: despite the filename, the visible concern is atomic coverage updates, not ThreadSanitizer hooks.

## `sources/llvm-project/clang/test/CodeGen/code-coverage.c`
- Purpose: broader gcov/coverage IR test covering file-info metadata, version encoding, initialization strategy, and pass-pipeline placement.
- Important symbols/configuration: compares coverage versions `B21*` and default, different targets including AIX, and `-fdebug-pass-manager` output.
- Dependencies/integration: checks internal constants for function/file info, `__llvm_gcov_init` vs `__llvm_covinit_functions`, `noredzone` on synthesized helpers, `!llvm.gcov` metadata, and new pass-manager sequencing with `GCOVProfilerPass`.
- Risks/study notes: mixes runtime-init ABI details with compiler-pipeline assertions; useful when changing coverage format versioning or pass registration.

## `sources/llvm-project/clang/test/CodeGen/code_align.c`
- Purpose: tests lowering of `[[clang::code_align(N)]]` loop attributes in C and C++.
- Important symbols/configuration: annotated `for`, `while`, `do`, and range-for loops; templated C++ case uses non-type template parameters.
- Dependencies/integration: checks `!llvm.loop` metadata contains `!"llvm.loop.align", i32 N`, usually alongside `!"llvm.loop.mustprogress"`.
- Risks/study notes: good example of loop metadata composition; the C++ range-for case shows metadata on the generated loop, not source syntax directly.

## `sources/llvm-project/clang/test/CodeGen/codegen-plugins.c`
- Purpose: verifies pass-plugin loading behavior from `-fpass-plugin`.
- Important symbols/configuration: uses LLVM example plugin `Bye`, toggled by `-mllvm -last-words`; runs in assembly, LLVM IR, and object-emission modes.
- Dependencies/integration: checks plugin output appears only when active, LLVM IR still emits normally, and binary output rejects the plugin-specific mode with an error.
- Risks/study notes: frontend-driver integration test for LLVM pass plugins; environment requires `plugins` and `llvm-examples`.

## `sources/llvm-project/clang/test/CodeGen/codemodels.c`
- Purpose: checks mapping from `-mcmodel` frontend options to LLVM module flags.
- Important symbols/configuration: covers `tiny`, `small`, `kernel`, `medium`, `large`, and default.
- Dependencies/integration: expects module flag `!"Code Model"` with integer values `0..4`, or absence under default.
- Risks/study notes: module-flag-only test; ABI/linking implications are indirect but important.

## `sources/llvm-project/clang/test/CodeGen/coff-aarch64-type-sizes.c`
- Purpose: validates target datalayout/triple and fundamental type sizes for AArch64 Windows.
- Important symbols/configuration: one function per type category (`short`, `long`, `__int128`, `__fp16`, complex types, `_Bool`, `__WCHAR_TYPE__`, enum).
- Dependencies/integration: all checks are constant-folded `sizeof` or signedness results in emitted IR, plus target datalayout/triple headers.
- Risks/study notes: this is ABI-baseline coverage; `long` being 4 bytes and `wchar_t` being 2-byte unsigned are the notable Windows-specific facts.

## `sources/llvm-project/clang/test/CodeGen/complex-builtins-2.c`
- Purpose: tests optimized lowering of complex conjugation builtins.
- Important symbols/configuration: `test__builtin_conjf`, `test__builtin_conj`, `test__builtin_conjl`.
- Dependencies/integration: checks each builtin becomes a sign flip (`fneg`) of the imaginary component in IR.
- Risks/study notes: tight canonicalization test showing these builtins do not need library calls.

## `sources/llvm-project/clang/test/CodeGen/complex-builtins-3.c`
- Purpose: regression test for constant folding and runtime behavior of `conj`, `creal`, and `cimag` builtins.
- Important symbols/configuration: `main` compares builtin results for volatile runtime values and compile-time constants across `float`, `double`, and `long double`.
- Dependencies/integration: the only explicit check is `CHECK-NOT: link_error`, meaning constant cases should fold away and never reference the failure stub.
- Risks/study notes: serves more as a compile-time folding guard than an IR-structure test.

## `sources/llvm-project/clang/test/CodeGen/complex-builtins.c`
- Purpose: large declaration/attribute test for many complex math builtins, especially their emitted library signatures and memory-effect attributes under `-fmath-errno` vs default.
- Important symbols/configuration: covers `cabs`, `cacos`, `ccos`, `cexp`, `cproj`, `cpow`, `csqrt`, etc.; explicitly checks that `creal`, `cimag`, and `conj` do not lower to libcalls.
- Dependencies/integration: validates emitted function prototypes and attributes like `memory(none)`, `nounwind`, and `willreturn` for different precisions and ABI passing conventions.
- Risks/study notes: this file documents which complex builtins remain pure intrinsics/IR transformations and which map to external libcalls with errno-sensitive attributes.

## `sources/llvm-project/clang/test/CodeGen/complex-compound-assign-bitfield.c`
- Purpose: regression test for compound assignment from a complex expression into a `bool` bitfield.
- Important symbols/configuration: `struct Bits` with 1-bit `bool b`; statement `x.b += __builtin_complex(-1.0f, 0.0f);`.
- Dependencies/integration: checks the read-modify-write sequence: extract bitfield, convert to float, compute truthiness, then rebuild/store the containing integer with shifts and masks.
- Risks/study notes: this is a delicate lowering corner where bitfield packing, boolean semantics, and complex-to-scalar conversion interact.
