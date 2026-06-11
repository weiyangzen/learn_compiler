## `sources/llvm-project/clang/test/CodeGen/temporary-lifetime-exceptions.cpp`
Purpose: checks that `llvm.lifetime.end` is emitted for nested temporaries even on exception unwinding. Important symbols are `A`, `Baz`, and `Test1`; config uses `-fexceptions -fcxx-exceptions -std=c++11 -O1`, and the key risk is EH cleanup regression where partially constructed temporaries lose lifetime markers.

## `sources/llvm-project/clang/test/CodeGen/temporary-lifetime.cpp`
Purpose: broad coverage for temporary lifetime markers with and without a destructor. Symbols `A`, `Foo`, `Bar`, `Baz`, and `Test1`-`Test7` exercise scope blocks, nested refs, `if`/`for` initializers, scalar temporaries, and class temporaries under `WITH_DTOR`; the fragile area is full-expression cleanup ordering and destructor-sensitive emission of `lifetime.start/end`.

## `sources/llvm-project/clang/test/CodeGen/tentative-decls.c`
Purpose: validates C tentative-definition lowering for incomplete arrays, incomplete structs, and `static` tentatives. Symbols `r`, `a`, `x`, `y`, `b`, `c`, `c5`, `f0`, `f1`, `func`, and `callfunc` show size resolution, linkage, and “latest tentative wins”; risk is wrong final size or linkage for late-completed declarations.

## `sources/llvm-project/clang/test/CodeGen/thin_link_bitcode.c`
Purpose: ensures `-fthin-link-bitcode` is accepted by the driver and that thin-link bitcode can omit debug info. `main` is trivial; the meaningful dependencies are `%clang`, `%clang_cc1`, and `llvm-bcanalyzer`, with the main risk being accidental debug metadata retention or the flag being ignored on the thin-link path.

## `sources/llvm-project/clang/test/CodeGen/thinlto-clang-diagnostic-handler-in-be.c`
Purpose: checks that the ThinLTO backend, when compiling IR with `%clang_cc1 -x ir`, still routes diagnostics through Clang. Symbols `sum`, `bar`, and `foo` are paired with profile-use inputs and remark/warning checks; the integration risk is losing analysis remarks or misreporting profile diagnostics in backend-only compilation.

## `sources/llvm-project/clang/test/CodeGen/thinlto-debug-pm.c`
Purpose: verifies that ThinLTO backend optimization level controls pass pipeline selection. `foo` is just a trigger; the important configuration is `-fdebug-pass-manager` under `-O2` vs `-O0`, and the risk is backend pass manager defaulting to the wrong opt level.

## `sources/llvm-project/clang/test/CodeGen/thinlto-emit-llvm.c`
Purpose: proves the ThinLTO backend path supports `-emit-llvm` and `-emit-llvm-bc`, not just object emission. `foo` is the only symbol; the test integrates `%clang_cc1` with a generated ThinLTO index, and the risk is backend code paths being object-only.

## `sources/llvm-project/clang/test/CodeGen/thinlto-inline-asm.c`
Purpose: checks that module-level inline asm is still parsed with AT&T syntax even when `-mllvm -x86-asm-syntax=intel` is present. Symbols are `foo` and asm-defined `bar`; integration point is ThinLTO bitcode emission plus `llvm-lto2 dump-symtab`, and the risk is command-line asm-syntax leakage into module asm parsing.

## `sources/llvm-project/clang/test/CodeGen/thinlto-inline-asm2.c`
Purpose: tests ThinLTO internalization when a definition is only referenced from inline asm. `ref` references `ff_h264_cabac_tables` invisibly to the IR symtab, while `__attribute__((used))` on the definition forces retention; the risk is internalizing or dropping symbols that only asm can see.

## `sources/llvm-project/clang/test/CodeGen/thinlto-loop-vectorize-pm.c`
Purpose: verifies that loop-vectorize and interleave options propagate through the ThinLTO backend. `foo` is a simple store loop; the key knobs are `-vectorize-loops` plus `-mllvm` overrides, and the main risk is option precedence or opt-level gating being lost after ThinLTO handoff.

## `sources/llvm-project/clang/test/CodeGen/thinlto-slp-vectorize-pm.c`
Purpose: verifies SLP vectorization option propagation through ThinLTO backend execution. `foo` is a reduction-like loop checked for `extractelement`; the risk is backend failure to respect `-vectorize-slp` or `-mllvm -vectorize-slp=false`.

## `sources/llvm-project/clang/test/CodeGen/thread-specifier.c`
Purpose: covers `__thread` lowering, TLS models, and local/static TLS declarations across multiple triples. Symbols `a`-`j`, local statics `e`/`f`/`a`, and function `c`, `d`, `f` validate emitted `thread_local` globals and TLS model attributes; risk is target-specific TLS model mismatches or unexpected wrapper generation.

## `sources/llvm-project/clang/test/CodeGen/thread_local.c`
Purpose: ensures C23 `thread_local` and `_Thread_local` are codegen-equivalent. `func` defines internal TLS statics and references extern TLS globals `k`/`l`; the important dependency is `llvm.threadlocal.address`, and the risk is keyword-specific lowering divergence.

## `sources/llvm-project/clang/test/CodeGen/tls-maxalign-modflag.c`
Purpose: checks PS4/PS5-specific module metadata for max TLS alignment. `main` is incidental; the meaningful output is `llvm.module.flags` containing `"MaxTLSAlign", i32 256`, and the risk is target ABI metadata omission.

## `sources/llvm-project/clang/test/CodeGen/tls-model.cpp`
Purpose: validates default and explicit TLS model lowering, plus C++ TLS objects and guard emission. Symbols `x`, `_ZZ1fvE1y`, `z`, `s1`, `t1`, and `__tls_guard` are checked across GD/LD/IE/LE modes; the fragile area is propagation of global `-ftls-model` versus per-variable overrides.

## `sources/llvm-project/clang/test/CodeGen/transparent-union-redecl.c`
Purpose: tests redeclaration compatibility when transparent unions and plain scalar parameters are mixed, including K&R syntax. Symbols `TU`, `f0`-`f3`, and `knrStyle` show when IR uses union coercion vs plain `i32`; risk is ABI instability when merging redeclarations.

## `sources/llvm-project/clang/test/CodeGen/transparent-union-type.c`
Purpose: exercises target ABI lowering for transparent unions over signed/unsigned integer, enum, pointer, and `long` members. Symbols `tu_c_t`, `tu_s_t`, `tu_us_t`, `tu_l_t`, `etest_t`, `tu_ptr_t`, and `ftest0`-`ftest6` check ext/sign/zero extension and 32/64-bit width behavior; the risk is per-target calling convention drift.

## `sources/llvm-project/clang/test/CodeGen/transparent-union.c`
Purpose: checks transparent union call lowering, direct calls, indirect calls, and attribute placement before vs after the typedef name. Symbols `transp_t0`, `f0`, `f1_0`, and `f1_1` verify that callers pass the underlying pointer-shaped value; risk is parser attribute placement altering ABI.

## `sources/llvm-project/clang/test/CodeGen/trapv.c`
Purpose: validates `-ftrapv` lowering for signed arithmetic only. `test0`-`test3` distinguish unsigned add, signed add, pre/post increment, and division/remainder cases; the main risk is over-instrumenting operations that `-ftrapv` should leave alone.

## `sources/llvm-project/clang/test/CodeGen/tsan-instrprof-atomic.c`
Purpose: checks that atomic profile-update mode avoids plain loads that would undermine TSan-compatible instrumentation. `foo` is empty on purpose; the integration point is profile instrumentation under both `%clang_cc1` and driver paths, and the risk is non-atomic counter access surviving optimization.

## `sources/llvm-project/clang/test/CodeGen/tune-cpu.c`
Purpose: ensures `-tune-cpu` is preserved as an LLVM function attribute distinct from `target-cpu`. `baz` is a stub; the risk is backend tuning hints being dropped before attribute emission.

## `sources/llvm-project/clang/test/CodeGen/typedef-func.c`
Purpose: smoke test for typedef’d function types used as declarations and parameters. Symbols `filter_func_t`, `mono_filter`, `addfilter2`, and `setup_filters` cover function-type typedef parsing and pointer decay; the main study note is that this is mostly parser/codegen stability coverage.

## `sources/llvm-project/clang/test/CodeGen/typedef.c`
Purpose: minimal typedef desugaring test for anonymous struct and pointer alias use. `Value`, `PValue`, and `get_value` only verify that member access through the typedef chain lowers normally; risk is negligible and mainly baseline-oriented.

## `sources/llvm-project/clang/test/CodeGen/typedef_alignment_mismatch_warning.cpp`
Purpose: diagnostic coverage for alignment mismatch warnings when less-aligned objects are passed by pointer/reference or via `this`. Important symbols are `Aligned2Int`, `Aligned8Int`, the many local aligned structs, lambdas, operators, `new`, function pointers, and `memberFnAssignment`; risks are missing warning coverage on `this`, operators, packed members, and typedef-vs-using behavior.

## `sources/llvm-project/clang/test/CodeGen/types.c`
Purpose: smoke test for incomplete, self-referential, and mutually recursive types in C codegen. Symbols `FileName`, `ieeeExternal`, `MpegEncContext`, `Village`, `List`, and `test1`-`test3` show several completion paths; study focus is type completion, not IR pattern details.

## `sources/llvm-project/clang/test/CodeGen/ubsan-aggregate-null-align.c`
Purpose: checks UBSan null/alignment/array-bounds instrumentation around aggregate loads and stores in both C and C++. Symbols `AGG`, `test_lhs_*`, `test_rhs_*`, `test_init_*`, `test_oob_*`, and `test_cxx_*` verify handler placement around `memcpy`; the risk is C and C++ taking different code paths, especially for LHS assignment.

## `sources/llvm-project/clang/test/CodeGen/ubsan-asan-noreturn.c`
Purpose: verifies coexistence of ASan no-return handling and UBSan unreachable after a declared `noreturn` call. `calls_noreturn` and `my_longjmp` are the key symbols; the risk is attribute handling or CFG cleanup removing one sanitizer hook.

## `sources/llvm-project/clang/test/CodeGen/ubsan-bitfield-conversion.c`
Purpose: validates `implicit-bitfield-conversion` instrumentation for stores, increments, and compound assignments into bitfields. `xx`, `vxx`, and `foo1`-`foo4` show the bitfield extract/repack flow; risk is missing handlers after compound ops or wrong signedness reconstruction.

## `sources/llvm-project/clang/test/CodeGen/ubsan-builtin-checks.c`
Purpose: checks UBSan instrumentation for invalid builtin inputs to `ctz`, `clz`, and `assume`. Symbols `check_ctz`, `check_clz`, and `check_assume` also split targets that want poison vs non-poison intrinsics; the integration risk is frontend omission of runtime checks even when LLVM intrinsics encode behavior.

## `sources/llvm-project/clang/test/CodeGen/ubsan-conditional.c`
Purpose: ensures sanitized float divide-by-zero in a conditional expression preserves branch structure and does not eagerly evaluate the dead arm. Symbol `f` depends on global `_Bool b`; risk is aggressive folding or sanitizer insertion changing short-circuit semantics.

## `sources/llvm-project/clang/test/CodeGen/ubsan-function-attributed.c`
Purpose: checks that `-fsanitize=function` hashes encode ABI-relevant function attributes and prototype shape. Symbols `f`, `g`, `f_no_prototype`, and `g_no_prototype` compare emitted hash constants; the risk is unstable or incomplete hash construction.

## `sources/llvm-project/clang/test/CodeGen/ubsan-function-sugared.cpp`
Purpose: tests function sanitizer metadata and call-site checks for sugared/deduced function types. `fun` gets `!func_sanitize`, and `caller` reads the metadata prefix before indirect call; risk is hash mismatch due to ABI naming or sugared type canonicalization.

## `sources/llvm-project/clang/test/CodeGen/ubsan-function.c`
Purpose: isolates the rule that prototyped function pointers get UBSan function checks while old-style `void (*)()` does not. `call_no_prototype` and `call_prototype` are the full surface; risk is over-checking unprototyped calls.

## `sources/llvm-project/clang/test/CodeGen/ubsan-function.cpp`
Purpose: full C++ function-sanitizer coverage, including ARM ptrmask, pointer authentication, and `[[clang::cfi_unchecked_callee]]` opt-out. Symbols `fun`, `caller`, `fun2`, `unchecked_t`, and `caller2` define the integration points; risk is sanitizer interaction with CFI/ptrauth and false positives on unchecked callees.

## `sources/llvm-project/clang/test/CodeGen/ubsan-ignorelist-vfs.c`
Purpose: checks UBSan ignorelist loading through a VFS overlay, including missing mapped files. Symbols `hash` and `add` validate per-function suppression while RUN lines stress virtual path resolution; risk is incorrect overlay lookup or wrong ENOENT reporting.

## `sources/llvm-project/clang/test/CodeGen/ubsan-ignorelist.c`
Purpose: plain-file counterpart to the VFS ignorelist test. `hash` should be suppressible by function or source ignorelists while `add` remains instrumented unless the whole file is ignored; risk is ignorelist matching at the wrong granularity.

## `sources/llvm-project/clang/test/CodeGen/ubsan-noreturn.c`
Purpose: ensures `-fsanitize=unreachable` still emits the builtin-unreachable handler inside a `noreturn` function definition. `f` is the only symbol; risk is noreturn analysis short-circuiting sanitizer emission.

## `sources/llvm-project/clang/test/CodeGen/ubsan-pass-object-size.c`
Purpose: tests how `pass_object_size` influences UBSan array-bounds instrumentation. Symbols `foo`, `bar`, `baz`, `mat`, `pat`, `cat`, and `bat` distinguish object-size kinds, zero-sized types, shadowing that loses metadata, and normal array parameters; the fragile part is metadata propagation through local aliases.

## `sources/llvm-project/clang/test/CodeGen/ubsan-pointer-overflow.c`
Purpose: validates pointer-overflow instrumentation on array, VLA, pointer-array, struct, and function-pointer arithmetic. Symbols `fixed_len_array`, `variable_len_array`, `pointer_array*`, `struct_index`, `function_pointer_arith`, and `dont_emit_checks_for_no_op_GEPs` cover both positive and negative cases; risk is width/sign handling on index math and over-instrumenting no-op GEPs.

## `sources/llvm-project/clang/test/CodeGen/ubsan-promoted-arith.cpp`
Purpose: checks sanitizer decisions after integer promotions in C++. Functions `add*`, `sub*`, `mul*`, `div*`, `rem*`, `inc*`, and `vrem` span `char`, `uchar`, `ushort`, enums, and vectors; the study point is that the sanitizer follows the promoted operation type, not just the source spelling.

## `sources/llvm-project/clang/test/CodeGen/ubsan-shift-bitint.c`
Purpose: validates shift-exponent UBSan logic for `_BitInt` widths, especially truncated exponent values and literal folding. Symbols `test_left/right_*` show unsigned and signed exponent forms; risk is false positives/negatives caused by re-extending exponents to the wrong width.

## `sources/llvm-project/clang/test/CodeGen/ubsan-shift.c`
Purpose: tests classic shift sanitizers on mixed-width operands and nested shifts. `f1`-`f6` check exponent bounds and left-shift base overflow calculations after promotions; the risk is using the wrong IR bit width for either the shift count or overflow check.

## `sources/llvm-project/clang/test/CodeGen/ubsan-strip-path-components.cpp`
Purpose: checks filename rewriting inside UBSan source-location metadata via `-fsanitize-undefined-strip-path-components`. `f` passes `__FILE__` and triggers unreachable; the risk is off-by-one stripping across absolute, relative, and platform-specific paths.

## `sources/llvm-project/clang/test/CodeGen/ubsan-trap-merge.c`
Purpose: exhaustive regression test for UBSan overflow lowering under trap mode, full handlers, minimal runtime, and sanitize-merge toggles. Symbols `f`, `g`, `h`, and `m` generate distinct and repeated overflow sites; the core risks are block merging, `nomerge` attribute attachment, and consistent branch-weight metadata.

## `sources/llvm-project/clang/test/CodeGen/ubsan-type-ignorelist.cpp`
Purpose: verifies type-based ignorelisting for UBSan `vptr` downcast checks. `Bar`, `Foo`, global `bar`, and `checkme` are the only visible pieces; risk is matching ignorelist entries against the wrong mangled typeinfo symbol.

## `sources/llvm-project/clang/test/CodeGen/ubsan-volatile.c`
Purpose: ensures volatile dereferences are not instrumented by UBSan null/alignment/object-size/vptr. `volatile_null_deref` is the entire case; the risk is sanitizers violating volatile semantics with inserted checks.

## `sources/llvm-project/clang/test/CodeGen/ucn-identifiers.c`
Purpose: lexical/codegen smoke test for universal-character-name identifiers and direct UTF-8 spelling in source. All forms of `über` must resolve to the same declaration; the study note is normalization of identifier spellings, not IR semantics.

## `sources/llvm-project/clang/test/CodeGen/uint128_t.c`
Purpose: smoke test for `__uint128_t` arithmetic in a multiply/divide pipeline across Darwin and AIX/XCOFF. Symbols `numer`, `denom`, and `f` matter; risk is target/object-format support for 128-bit integer codegen.

## `sources/llvm-project/clang/test/CodeGen/unaligned-decl.c`
Purpose: checks declaration-side semantics of MS `__unaligned`. Globals `a1`-`a4` and pointers `p1`-`p3` distinguish unaligned object storage from unaligned pointee type; risk is parser binding the qualifier to the wrong declarator component.

## `sources/llvm-project/clang/test/CodeGen/unaligned-expr.c`
Purpose: operational coverage for `__unaligned` loads/stores across globals, locals, pointers, arrays, typedefs, decayed params, `__alignof__`, and structs. Tests `test1`-`test23` verify emitted `align 1` where required; risk is any expression path normalizing back to natural alignment.

## `sources/llvm-project/clang/test/CodeGen/unaligned-field.c`
Purpose: ensures `__unaligned` on fields changes access alignment semantics, not layout. `struct A` and `A2` are checked only via IR type layout; risk is ABI layout regression.

## `sources/llvm-project/clang/test/CodeGen/unaligned-memcpy.c`
Purpose: pure smoke test that a local array initialization case does not break IR emission. `bork` with `char Qux[33] = {0}` has no FileCheck assertions; study note is that the file exists for crash/regression coverage.

## `sources/llvm-project/clang/test/CodeGen/unaligned-struct-copy.c`
Purpose: verifies that field stores and whole-struct copies through `__unaligned struct S1 *` use byte alignment. `test1` and `test2` check both scalar member access and aggregate copy on multiple targets/languages; risk is optimization reintroducing naturally aligned accesses.

## `sources/llvm-project/clang/test/CodeGen/unified-lto-pipeline.c`
Purpose: validates `-funified-lto` pass pipeline and output equivalence relative to thin/full LTO modes. Symbols `foo` and `bar` are trivial; the integration surface is pass-manager debug output and bitcode comparison, with risk in frontend pass-pipeline divergence.

## `sources/llvm-project/clang/test/CodeGen/union-align.c`
Purpose: regression test that loading a vector member from a union preserves vector alignment. `u_t` contains scalar arrays and `__m128`; the risk is union access falling back to the smallest-member alignment and generating misaligned vector loads.

## `sources/llvm-project/clang/test/CodeGen/union-init.c`
Purpose: stress test for nested union/struct constant initialization with self-referential addresses. Symbols `PyGC_Head`, `gc_generation`, `generations`, and `GEN_HEAD` exercise constant-expression lowering; risk is incorrect address folding inside nested aggregate initializers.

## `sources/llvm-project/clang/test/CodeGen/union-init2.c`
Purpose: covers union initialization edge cases: self-pointer initialization, zero-init of array-vs-scalar union storage, and a C++ union containing an empty struct. Symbols `r`, `y`, and `foo`; risk is emitting illegal or nonsensical constants for empty/union initializers.

## `sources/llvm-project/clang/test/CodeGen/union-non-trivial-member.cpp`
Purpose: checks synthesized constructors for unions with default member initializers and non-trivial members in C++17. Symbols `non_trivial_constructor`, `UnionInt`, `UnionNonTrivial`, `UnionNonTrivialEqualInit`, and `f` show whether the chosen active member is stored or constructed; risk is missing or wrong implicit ctor generation.

## `sources/llvm-project/clang/test/CodeGen/union-tbaa1.c`
Purpose: validates TBAA assignment around aligned union aliasing and temporary arrays. `vect32`, `fred`, and `bar` combine int-array math with union field reinterpretation; risk is over-precise alias metadata across union-punned accesses.

## `sources/llvm-project/clang/test/CodeGen/union.c`
Purpose: broad union smoke test covering member stores/loads, anonymous unions, enum members, large arrays, bitfields, packed anonymous unions, and zero-width bitfields. Important symbols include `u_tag`, `value`, `S65`, `q`, `RR`, `T0`, and `u2`; study note is breadth rather than a single focused regression.

## `sources/llvm-project/clang/test/CodeGen/unique-internal-linkage-names.c`
Purpose: ensures `-funique-internal-linkage-names` does not break overloaded extern/static declarations in C. Symbols `overloaded_external`, `overloaded_internal`, and `markUsed` verify a unique internal name plus sample-profile-related attrs; risk is name uniquing interacting badly with redeclarations.

## `sources/llvm-project/clang/test/CodeGen/unique-internal-linkage-names.cpp`
Purpose: checks unique suffixing of internal-linkage C++ symbols, including anonymous namespaces, local statics, multiversioning, and local-class methods. Symbols `glob`, `foo`, `getM`, `mver` variants, anonymous `A`, and `test`; risk is missing or inconsistent uniquing on resolvers or target clones.

## `sources/llvm-project/clang/test/CodeGen/unique-source-file-names.c`
Purpose: verifies emission of the `"Unique Source File Identifier"` module flag. There is no meaningful runtime code; the risk is simply dropping the metadata when the option is present.

## `sources/llvm-project/clang/test/CodeGen/unreachable-ret.c`
Purpose: ensures calls to a declared `noreturn` function terminate IR with `unreachable`, even in non-void functions. Symbols `f1`, `f2`, and `abort` are minimal; risk is stray return paths surviving CFG cleanup.

## `sources/llvm-project/clang/test/CodeGen/unreachable.c`
Purpose: verifies dead/unreachable statements do not survive into emitted IR. Symbols `f0`-`f3`, external `abort`, and `unreachable` cover dead after-return, dead after-goto, and dead after noreturn call; risk is bogus references to truly unreachable callees.

## `sources/llvm-project/clang/test/CodeGen/unsigned-overflow-minimal.c`
Purpose: checks minimal-runtime UBSan handler selection for unsigned add/sub/mul overflow. Globals `li/lj/lk` and `testlong*` functions are the full surface; risk is mapping to the non-minimal handler family.

## `sources/llvm-project/clang/test/CodeGen/unsigned-overflow.c`
Purpose: validates full UBSan lowering for unsigned overflow on 32-bit and 64-bit ops, including pre/post increment. Globals `li/lj/lk` and `ii/ij/ik` plus `testlong*`/`testint*` functions check `llvm.u*with.overflow` intrinsics and handler calls; risk is missing instrumentation on increment forms or width mismatches.

## `sources/llvm-project/clang/test/CodeGen/unsigned-promotion.c`
Purpose: demonstrates that promoted unsigned small types behave differently under signed-vs-unsigned overflow sanitizers. `testshortmul` on `unsigned short` uses signed-overflow checking after promotion to `int`, but unsigned-overflow mode does not use overflow intrinsics here; risk is sanitizing based on source type instead of promoted type.

## `sources/llvm-project/clang/test/CodeGen/unsigned-shift-base.c`
Purpose: checks `unsigned-shift-base` instrumentation for left shifts of unsigned values. `lsh_overflow` shows exponent-range checking, shifted-out-bit analysis, and a single handler path; risk is accidentally reusing signed-shift overflow logic.

## `sources/llvm-project/clang/test/CodeGen/unsigned-trapv.c`
Purpose: tests interaction between `-ftrapv` and unsigned-overflow UBSan. `test_signed` should trap only signed overflow, while `test_unsigned` should still call UBSan handlers even when `-ftrapv` is also enabled; risk is one mode suppressing the other.

## `sources/llvm-project/clang/test/CodeGen/unwind-attr.c`
Purpose: validates frontend inference of `nounwind`/unwind-related attributes with and without `-fexceptions`, and special handling for weak functions. Symbols `test0`-`test2` and `opaque` show when Clang can infer `nounwind`; risk is over-inference under exception-enabled builds.

## `sources/llvm-project/clang/test/CodeGen/use-sample-profile-attr.c`
Purpose: ensures `"use-sample-profile"` is attached only when sample PGO input is enabled. `func` is trivial; the only real integration point is option-to-attribute plumbing.

## `sources/llvm-project/clang/test/CodeGen/user-func-gnu-inline-redecl.c`
Purpose: checks that a later non-`gnu_inline` redeclaration/definition wins for optimization. `some_size`, `mycall`, and `yourcall` should all resolve to the out-of-line body returning `2`; risk is preserving GNU inline semantics too aggressively after redeclaration.

## `sources/llvm-project/clang/test/CodeGen/utf16-cfstrings.c`
Purpose: validates UTF-16 constant emission for `__builtin___CFStringMakeConstantString`. `CFSTR("überhund")` is expected to lower into `__TEXT,__ustring` with correct code units; risk is incorrect Unicode transcoding or section placement.

## `sources/llvm-project/clang/test/CodeGen/uwtable-attr.c`
Purpose: checks how function `uwtable` attrs and module `uwtable` flags respond to unwind-table options in C and C++. Symbol `f` is the visible function, with C++ introducing a destructor path; risk is inconsistent sync/async encoding between function attrs and module flags.

## `sources/llvm-project/clang/test/CodeGen/varargs-with-nonzero-default-address-space.c`
Purpose: tests varargs lowering when the default address space is nonzero, here SPIR-V/CUDA device-style `addrspace(4)`. `testva` uses `va_start`, `va_arg`, `va_copy`, and `va_end` on a struct and an `int`; risk is calling generic-pointer vararg intrinsics or misaligning arg loads in nonzero addrspaces.

## `sources/llvm-project/clang/test/CodeGen/varargs.c`
Purpose: covers miscellaneous varargs codegen edges: `va_arg` on typedefs, function pointers passed as varargs, VLA types in `typeof`, and C23 `va_start` spelling equivalence. Symbols `focus_changed_cb`, `function_as_vararg`, `vla`, and `noargs`; risk is crashes or mismatch between legacy and C23 builtin forms.

## `sources/llvm-project/clang/test/CodeGen/variable-array.c`
Purpose: regression test that VLA bounds in `sizeof` contexts still evaluate side effects. Functions `a`, `b`, and `c` call `puts` from array bound expressions; the critical study point is that type computation here is not side-effect-free.

## `sources/llvm-project/clang/test/CodeGen/variadic-gpfp-x86.c`
Purpose: checks x86_64 SysV `va_arg` classification for a mixed FP/integer aggregate. `struct Bar` and `foo(__builtin_va_list)` validate use of the FP offset and overflow area logic; risk is fetching the struct from the wrong register save area.

## `sources/llvm-project/clang/test/CodeGen/variadic-null-win64.c`
Purpose: verifies Win64’s special widening of null pointer constants in prototyped variadic calls, but not in K&R/unprototyped calls. Symbols `v`, `kr`, and `f` make the ABI split explicit; risk is generating an `i32 0` null in Win64 varargs where `i64 0` is required.

## `sources/llvm-project/clang/test/CodeGen/variadic-nvptx.c`
Purpose: validates NVPTX varargs lowering and default promotions for scalars, structs, vectors, and small aggregates. Symbols `foo`, `bar`, `varargs_simple`, `varargs_complex`, and `S`; risk is device-side ABI mismatches in promoted argument packing.

## `sources/llvm-project/clang/test/CodeGen/ve-abi.c`
Purpose: broad VE ABI conformance test for sign/zero extension, complex return/passing, large integer widths, and old-style declarations behaving as variadic. Symbols `fun_*` and `func`/`hoge`; risk is ABI lowering drift for sub-64-bit integers or complex values.

## `sources/llvm-project/clang/test/CodeGen/veclib-darwin-libsystem-m.c`
Purpose: ensures `-fveclib=Darwin_libsystem_m` reaches LLVM vectorization so loop vectorization can emit `_simd_sin_f4`. `apply_sin` is the single loop under test; risk is veclib selection being lost before vectorizer cost-model/codegen.

## `sources/llvm-project/clang/test/CodeGen/vecshift.c`
Purpose: extensive vector-shift lowering coverage for vector-size and ext-vector types. Globals of many vector element widths plus `foo` exercise scalar splats, trunc/zext of shift counts, vector-vector shifts, and compound assignments; risk is incorrect element-type conversion for shift amounts.

## `sources/llvm-project/clang/test/CodeGen/vector-alignment.c`
Purpose: checks alignment rules for vector globals across SSE, AVX, and AVX512, including bool ext-vectors and explicit `aligned` overrides. Symbols `v1`-`v12b` cover size-based alignment, target-max capping, and non-power-of-two widths; risk is backend-visible global alignment differing from target ABI expectations.

## `sources/llvm-project/clang/test/CodeGen/vector-convert-boolean.cpp`
Purpose: verifies conversion from arithmetic ext-vectors to boolean ext-vectors and the ABI form of returning packed `<N x i1>`. Overloaded `foo` for `v1i`, `v8i`, `v16i`, and `v32i` all use `icmp ne` against zero; risk is wrong return packing or byval handling for the source vectors.

## `sources/llvm-project/clang/test/CodeGen/vector-scalar.c`
Purpose: checks that scalar arithmetic with vector types lowers by splatting the scalar operand. Symbols `uchar4`, `uchar4_ext`, and functions `add2`, `sub2`, `mul2`, `div2`, `div3_ext`; risk is accidental scalarization or wrong signedness on division.

## `sources/llvm-project/clang/test/CodeGen/vector.c`
Purpose: mixed vector-codegen smoke test covering zero init, ext-vector globals, indexed vector access, MMX/SSE intrinsics, extract builtins, and lax scalar-vs-vector comparisons. Symbols `__v4hi`, `vec4`, `test1`-`test4`, `test_epi8`, `test_epi16`, and `lax_vector_compare1/2`; risk is nonstandard vector semantics regressing under optimization.

## `sources/llvm-project/clang/test/CodeGen/vector.cpp`
Purpose: checks C++ logical-not on vector operands. `test1` and `test2` confirm `!` becomes compare-to-zero followed by sign-extension into `int4`; risk is lowering `!` as bitwise negation or preserving boolean lanes instead of `int` lanes.

## `sources/llvm-project/clang/test/CodeGen/vectorcall.c`
Purpose: comprehensive Windows `__vectorcall` ABI coverage across x86/x64, small/large aggregates, HFAs, HVAs, odd-size vectors, return values, and register exhaustion order. Symbols `v1`-`v5`, `hfa1`-`hfa5`, `hva1`-`hva8`, `AddParticles`, `HVAAnywhere`, and the indirect vector/fp helpers exercise the classification logic; risk is very high in register assignment order and indirect/byval fallback rules.

## `sources/llvm-project/clang/test/CodeGen/verify-each.c`
Purpose: ensures `-llvm-verify-each` actually inserts verifier runs in normal and ThinLTO backend pass pipelines. `foo` is the trigger, and the meaningful dependency is `-fdebug-pass-manager`; risk is verifier hooks missing from one pipeline variant.

## `sources/llvm-project/clang/test/CodeGen/vfprintf.c`
Purpose: simple smoke test that `vfprintf` can be called with `__builtin_va_list`. `foo` forwards `ap` to `vfprintf`; the study note is basic builtin-va-list/libc prototype compatibility.

## `sources/llvm-project/clang/test/CodeGen/visibility.c`
Purpose: checks default/protected/hidden visibility propagation to globals, functions, `__private_extern__`, pragma-applied visibility, and implicit function declarations. Symbols `g_*`, `f_*`, `test1`-`test5`, `func`, `call`, and `call2` cover the surface; risk is implicit or redeclared entities inheriting the wrong visibility.

## `sources/llvm-project/clang/test/CodeGen/vla-2.c`
Purpose: verifies that an aligned VLA local produces an aligned `alloca`. `foo` with `int var[a] __attribute__((aligned(16)))` is minimal; risk is alignment attributes being ignored on VLA allocas.

## `sources/llvm-project/clang/test/CodeGen/vla-3.c`
Purpose: another aligned-VLA regression, this time with `char` arrays and additional unaligned locals. `vlaalign` is the only symbol; risk is frontends mishandling alignment when VLA sizes are arithmetic expressions.

## `sources/llvm-project/clang/test/CodeGen/vla-4.c`
Purpose: tests that side effects in VLA types used inside `_Atomic`, nested `typeof`, and parameter types are still evaluated. Symbols `f`, `h`, and `t1`-`t3` show calls in declaration contexts; risk is duplicate or elided evaluation of bound expressions.

## `sources/llvm-project/clang/test/CodeGen/vla.c`
Purpose: broad VLA codegen coverage: stack allocation, `sizeof`, element access, stacksave/restore, VLA parameter annotations, captured extents in pointer arithmetic, statement-expression/type tricks, and constant-vs-runtime bound behavior. Important symbols include `a`, `c`, `f0`, `f`, `g`, `f_8403108`, `function`, `function1`, `test2`, `test_PR8567`, `test4`, `test5`, `test6`, `test7`, `test8`, `test9`, `test10`, and `pr44406`; risks center on lifetime management, parameter attributes (`nonnull`, `dereferenceable`), and preserving runtime bound side effects.

## `sources/llvm-project/clang/test/CodeGen/vlt_to_pointer.c`
Purpose: validates decay and pointer arithmetic for pointers to VLA types, including function parameters and function returns involving runtime bounds. Symbols global `c`, functions `f`, `test`, and `main` compare addresses through `int (**v)[*m * 2]`; risk is losing captured extents when forming or comparing pointers to VLA objects.
