## `sources/llvm-project/clang/test/CodeGen/math-libcalls.c`
Purpose: regression test for Clang’s math builtin/libcall lowering across `-fmath-errno`, `-ffp-exception-behavior=maytrap`, optimization state, and target ABI differences. Key symbols/config: single driver `foo`, many libc math entry points, LLVM intrinsics/constrained intrinsics, and attribute classes like `READNONE`, `READONLY`, `NOT_READNONE`; integration role is to lock the CodeGen decision table for when Clang emits IR ops, LLVM intrinsics, or libcalls; main risk/study note is exact target/flag sensitivity, especially `errno`, constrained FP, GNU/Windows `fma`, and `x86_fp80` behavior.

## `sources/llvm-project/clang/test/CodeGen/matrix-cast.c`
Purpose: verifies matrix element-wise cast lowering for `matrix_type` vectors. Key symbols/config: 5x5 matrix typedefs over signed, unsigned, integer, and FP element types, with checks for `sext`, `zext`, `trunc`, `sitofp`, `uitofp`, `fptosi`, `fptoui`, and `fptrunc`; integration role is to pin semantic mapping from source casts to vector IR conversions; risk/study note is that signedness and destination element width drive the opcode, not the matrix container.

## `sources/llvm-project/clang/test/CodeGen/matrix-lowering-opt-levels.c`
Purpose: smoke test that matrix intrinsics do not survive any optimization level. Key symbols/config: `%clang` runs at `-O0` through `-Oz` with `-fenable-matrix`, function `f`, and `CHECK-NOT: @llvm.matrix`; integration role is pass-pipeline coverage for matrix lowering; study note is that this is intentionally broad and does not validate exact lowered IR shape.

## `sources/llvm-project/clang/test/CodeGen/matrix-type-builtins.c`
Purpose: exercises matrix builtins for transpose and column-major load/store on 32-bit and 64-bit Darwin. Key symbols/config: `__builtin_matrix_transpose`, `__builtin_matrix_column_major_load/store`, LLVM matrix intrinsics, pointer-width-dependent overloads (`.i32` vs `.i64`), volatile propagation, and struct-member access; integration role is to check frontend builtin lowering plus ABI-sensitive stride/alignment handling; risk/study note is that pointer size changes both intrinsic signature and emitted stride extension/truncation.

## `sources/llvm-project/clang/test/CodeGen/matrix-type-indexing.c`
Purpose: verifies matrix subscript lowering under row-major vs column-major layout. Key symbols/config: `-fmatrix-memory-layout=row-major|column-major`, global `Out`/`gM`, and checks for index arithmetic feeding `extractelement`/`insertelement`; integration role is to lock storage-order-dependent flattening of `[row][col]`; study note is that the same source indexing expression intentionally produces different linearized indices by layout mode.

## `sources/llvm-project/clang/test/CodeGen/matrix-type-operators-fast-math.c`
Purpose: validates matrix operator lowering when `-ffast-math` is enabled. Key symbols/config: floating matrix add/sub/mul/div, scalar splats via `insertelement`/`shufflevector`, `llvm.matrix.multiply`, and fast-math flags plus `nofpclass`; integration role is to ensure fast-math metadata survives matrix element-wise lowering and intrinsic calls; risk/study note is that only FP operators gain the relaxed flags, while integer/vector structure stays conventional.

## `sources/llvm-project/clang/test/CodeGen/matrix-type-operators.c`
Purpose: comprehensive matrix operator CodeGen coverage at `-O0` and `-O1`. Key symbols/config: floating/integer/unsigned matrices, matrix-matrix and matrix-scalar ops, multiplication/division, constant splats, indexing, `llvm.matrix.multiply`, and `llvm.assume` range checks in optimized indexing paths; integration role is broad regression coverage for source-level matrix semantics; risk/study note is that `OPT` checks mainly add TBAA and bounds assumptions, so changes in frontend alias or assumption strategy can break many assertions.

## `sources/llvm-project/clang/test/CodeGen/matrix-type.c`
Purpose: basic enablement/ABI test for `matrix_type` itself. Key symbols/config: `__has_extension(matrix_types)`, load/store of matrix values as LLVM vectors, parameter passing, returning matrices, struct embedding, and inline asm memory operand handling for a matrix object; integration role is foundational coverage for representation and ordinary C operations on matrix-typed values; study note is that storage alignment tracks element type, and inline asm sees the whole matrix as a vector-typed memory object.

## `sources/llvm-project/clang/test/CodeGen/may-alias.c`
Purpose: checks TBAA generation for `__attribute__((may_alias))`. Key symbols/config: `aliasing_int`, `Test1MA`, `-no-struct-path-tbaa` vs old/new path TBAA, and metadata tags rooted at omnipotent char; integration role is alias-analysis correctness coverage; risk/study note is that may-alias types must collapse to char-like aliasability, so the exact TBAA node shape changes by TBAA mode but not the semantic intent.

## `sources/llvm-project/clang/test/CodeGen/mcount-aix.c`
Purpose: verifies `-pg` function-entry instrumentation mapping on AIX. Key symbols/config: PowerPC AIX triples, functions `foo`/`bar`, and IR attribute `"instrument-function-entry-inlined"="__mcount"`; integration role is target-specific profiling instrumentation coverage; study note is that this test cares about the attribute on definitions, not inserted call bodies.

## `sources/llvm-project/clang/test/CodeGen/mcount.c`
Purpose: checks `-pg` instrumentation name selection across many targets and opt levels, plus `no_instrument_function`. Key symbols/config: `mcount`, `_mcount`, `__mcount` variants by target, attributes on `bar`/`foo`/`main`, and absence of instrumentation without `-pg`; integration role is cross-target ABI naming coverage for function-entry profiling; risk/study note is platform naming policy is the core contract, not call lowering.

## `sources/llvm-project/clang/test/CodeGen/mcu-struct-return.c`
Purpose: validates return ABI rules for empty/small/large structs and unions on `elfiamcu`. Key symbols/config: empty `U1`/`S1`, large `U2` via `sret`, small `U3`/`S2` in registers, and caller-side allocas/calls in `run`; integration role is target ABI coverage for aggregate returns; study note is zero-sized aggregates become `void`, while large aggregates switch to hidden sret pointers.

## `sources/llvm-project/clang/test/CodeGen/mdefault-visibility-export-mapping.c`
Purpose: tests AIX mapping from default visibility to `dllexport` under `-mdefault-visibility-export-mapping`. Key symbols/config: unspecified/default visibility, `#pragma GCC visibility`, explicit visibility attribute, and mapping modes `none|explicit|all`; integration role is frontend linkage/export policy coverage; risk/study note is only default-visible entities participate, and `-fvisibility=hidden` changes the unspecified baseline.

## `sources/llvm-project/clang/test/CodeGen/mdouble.c`
Purpose: confirms AVR `-mdouble=32|64` changes the C `double` type model. Key symbols/config: global `double x`, `sizeof(x)`, and checks for `double` vs `float` plus size `8` vs `4`; integration role is target type-lowering coverage; study note is this option rewrites the language-level meaning of `double`, not just codegen mode bits.

## `sources/llvm-project/clang/test/CodeGen/memalign-libcall.c`
Purpose: ensures `-fno-builtin-memalign` preserves a library call and attaches the correct function attrs. Key symbols/config: declaration of `memalign`, `test`, and attribute set `{ nobuiltin "no-builtin-memalign" }`; integration role is builtin suppression coverage; study note is the check is on call emission and call-site attrs, not semantics of allocation.

## `sources/llvm-project/clang/test/CodeGen/memccpy-libcall.c`
Purpose: same pattern as `memalign-libcall.c` for `memccpy`. Key symbols/config: `-fno-builtin-memccpy`, direct call from `test13`, and the `nobuiltin` attribute; integration role is libcall preservation coverage for another libc builtin candidate; risk/study note is fragile only to builtin-recognition policy.

## `sources/llvm-project/clang/test/CodeGen/memcmp-inline-builtin-to-asm.c`
Purpose: verifies that an inline user definition of `memcmp` is honored instead of folding straight to builtin IR. Key symbols/config: `AVAILABLE_EXTERNALLY` inline `memcmp` calling `__builtin_memcmp`, global `con_unify_unimap_p1`, and `con_unify_unimap_q1` calling `@memcmp`; integration role is builtin override/redefinition coverage; study note is the test expects a normal function call path, not direct `llvm.memcmp` lowering in the caller.

## `sources/llvm-project/clang/test/CodeGen/memcpy-inline-builtin-mutliple-decl.c`
Purpose: checks that Clang still synthesizes `memcpy.inline` when there are multiple forward declarations around the inline definition. Key symbols/config: mingw triple, forward decls of `memcpy`, inline body using `__builtin___memcpy_chk`, and `func` calling the synthesized inline symbol; integration role is builtin-replacement resolution coverage across redeclaration chains; risk/study note is declaration ordering is the point being protected.

## `sources/llvm-project/clang/test/CodeGen/memcpy-inline-builtin-no-extern.c`
Purpose: verifies synthesized builtin-inline helper symbols become `internal`, even without `extern` on one inline definition. Key symbols/config: inline `memcmp` and `memcpy`, renamed helpers `memcmp.inline`/`memcpy.inline`, and wrappers `bar`/`foo`; integration role is linkage hygiene coverage for builtin inline lowering; study note is symbol visibility, not call semantics, is the main contract.

## `sources/llvm-project/clang/test/CodeGen/memcpy-inline-builtin.c`
Purpose: end-to-end test for inline builtin wrappers of `memcpy` and `memmove`, including alternate attribute spelling and function-pointer use. Key symbols/config: `AVAILABLE_EXTERNALLY`, inline asm markers, builtin calls lowered to `llvm.memcpy`/`llvm.memmove`, wrapper calls in `foo`/`foo_alt`, and pointer selection in `bar`/`bar_alt`; integration role is the main regression test for Clang’s “rename inline builtin wrapper, but keep direct symbol semantics” behavior; risk/study note is direct calls inline through helper bodies, but taking the function address still targets the public symbol.

## `sources/llvm-project/clang/test/CodeGen/memcpy-no-nobuiltin-if-not-emitted.cpp`
Purpose: regression test that merely referencing `memcpy` does not force a `nobuiltin` emission side effect. Key symbols/config: inline builtin-backed `memcpy`, out-of-line declaration, and `a()` evaluating `(void)memcpy`; integration role is metadata/attribute cleanliness coverage; study note is there is no actual call here, so builtin suppression should stay absent.

## `sources/llvm-project/clang/test/CodeGen/memcpy-nobuiltin.c`
Purpose: checks how local inline `memcpy` definitions interact with builtin lowering and overflow diagnostics. Key symbols/config: inclusion of `memcpy-nobuiltin.inc`, modes `WITH_DECL` and `WITH_SELF_REFERENCE_DECL`, expected absence/presence of `@llvm.memcpy`, and an always-overflow warning on fixed buffer copy; integration role is combined CodeGen and semantic-diagnostic coverage; risk/study note is self-referential inline definitions are expected to produce `memcpy.inline` instead of recursive raw calls.

## `sources/llvm-project/clang/test/CodeGen/memcpy-nobuiltin.inc`
Purpose: helper include supplying alternate inline `memcpy` definitions. Key symbols/config: plain extern declaration, optional always-inline byte loop, and optional self-recursive wrapper; integration role is shared source fixture for the parent test; study note is the byte loop form intentionally avoids builtin emission while the self-reference form stresses wrapper synthesis.

## `sources/llvm-project/clang/test/CodeGen/memory-profile-filename.c`
Purpose: validates module-flag emission for MemProf output filenames. Key symbols/config: `-fmemory-profile`, optional custom path, and module flag `!"MemProfProfileFilename"`; integration role is frontend module metadata coverage for memory profiling; study note is default naming is `memprof.profraw`, while a directory argument prefixes that filename.

## `sources/llvm-project/clang/test/CodeGen/mempcpy-libcall.c`
Purpose: tests builtin lowering of `mempcpy` to `llvm.memcpy` plus end-pointer computation. Key symbols/config: `mempcpy` declaration, `test`, `llvm.memcpy.p0.p0.i64`, and `getelementptr` return value; integration role is specialized libcall canonicalization coverage; study note is the post-copy pointer arithmetic is the ABI-visible part that differentiates `mempcpy` from `memcpy`.

## `sources/llvm-project/clang/test/CodeGen/memprof-pgho.cpp`
Purpose: end-to-end test that MemProf-guided hot/cold allocation optimization composes with alloc-token instrumentation. Key symbols/config: split-file fixture, YAML profile, `-fmemory-profile-use`, `-mllvm -optimize-hot-cold-new`, `new char[10]`, alternate calls to `_Znam12__hot_cold_t` vs `__alloc_token__...`, and `!alloc_token`; integration role is pipeline interaction coverage between profile-guided heap optimization and sanitizer-like allocation tagging; risk/study note is the exact call target name and token metadata are the contract being frozen.

## `sources/llvm-project/clang/test/CodeGen/memprof.cpp`
Purpose: ensures MemProf instrumentation/use passes are actually scheduled. Key symbols/config: `-fdebug-pass-manager`, checks for `MemProfilerPass`, `ModuleMemProfilerPass`, and `MemProfUsePass`, plus raw profile merge step; integration role is pass-pipeline visibility coverage; study note is this test is about pass execution messages, not transformed IR details.

## `sources/llvm-project/clang/test/CodeGen/memtag-attr.cpp`
Purpose: verifies function-level `sanitize_memtag` attribute emission and opt-out. Key symbols/config: AArch64 target, `-fsanitize=memtag-stack` or `-fsanitize=memtag`, `HasSanitizeMemTag`, and `__attribute__((no_sanitize("memtag")))`; integration role is frontend function-attribute propagation coverage for MemTag; study note is the negative test proves opt-out strips the function attr even when MemTag is globally enabled.

## `sources/llvm-project/clang/test/CodeGen/memtag-globals-asm.cpp`
Purpose: large assembly-level test for AArch64 Android MemTag globals instrumentation. Key symbols/config: `.memtag` directives, many global/local/static/TLS/class/union/string/constructor cases, GOT-based accesses in `f`, and exclusions for zero-sized, const, TLS, and special-section objects; integration role is AsmPrinter/backend-facing coverage for which globals are tagged and how tagged globals are referenced; risk/study note is this file encodes policy boundaries, so section placement, constantness, TLS model, and GOT indirection are all important.

## `sources/llvm-project/clang/test/CodeGen/memtag-globals.cpp`
Purpose: IR-level counterpart for MemTag globals plus ignorelist and attribute suppression. Key symbols/config: `sanitize_memtag` global attr, `no_sanitize("memtag")`, `disable_sanitizer_instrumentation`, ignorelists included from `Inputs`, static locals, string literal, and external global; integration role is frontend marking policy coverage before AsmPrinter filtering; study note is section-based exclusions are not removed here, which the comments explicitly call out.

## `sources/llvm-project/clang/test/CodeGen/merge-attrs.c`
Purpose: regression test that repeated declarations of `malloc` merge attributes cleanly. Key symbols/config: two `malloc` declarations with `__nothrow__`, inline helper `__zend_malloc`, and caller `fontFetch`; integration role is declaration merging correctness coverage; study note is the file is intentionally minimal because the failure mode is usually duplicate/inconsistent attribute state during redeclaration merge.

## `sources/llvm-project/clang/test/CodeGen/merge-statics.c`
Purpose: verifies two declarations/definitions of the same static object become one LLVM global. Key symbols/config: `static struct s a;`, pointer initializer `ap1 = &a`, later definition with initializer, and single expected `@a`; integration role is global merging correctness coverage; study note is source order matters because the address is taken before the full definition appears.

## `sources/llvm-project/clang/test/CodeGen/micromips-attr.c`
Purpose: checks MIPS function attributes for `micromips` and `nomicromips`. Key symbols/config: functions `foo`/`nofoo` and attribute strings `"micromips"`/`"nomicromips"` on IR functions; integration role is target attribute lowering coverage; study note is this is attribute-only and does not validate emitted machine code mode changes.

## `sources/llvm-project/clang/test/CodeGen/microsoft-64bit-struct-align.cpp`
Purpose: validates Microsoft 64-bit global alignment rules for small structs on Windows targets. Key symbols/config: several struct sizes from 1 to 64 bytes and expected global `align` values 1/4/8/16; integration role is ABI layout coverage for MSVC-style data alignment; study note is alignment jumps are size-threshold driven, not “natural C array member” driven.

## `sources/llvm-project/clang/test/CodeGen/microsoft-call-conv-x64.c`
Purpose: shows that on Win64, `__fastcall` and `__stdcall` do not alter IR calling convention. Key symbols/config: functions `f1`/`f2`/`f4`/`f5`, function pointers, K&R-style `f7`, and plain `call void @...()` checks; integration role is x64 Microsoft calling-convention normalization coverage; study note is contrast with the 32-bit file is the important learning point.

## `sources/llvm-project/clang/test/CodeGen/microsoft-call-conv.c`
Purpose: 32-bit counterpart validating explicit x86 calling conventions. Key symbols/config: `__fastcall`, `__stdcall`, `__thiscall`, `__vectorcall`, function pointers, K&R `f7`, and variadic exceptions where some conventions drop back to default; integration role is IR calling-convention lowering coverage on i386; risk/study note is variadic fastcall/stdcall cannot preserve their special CC, which the checks document.

## `sources/llvm-project/clang/test/CodeGen/microsoft-no-common-align.c`
Purpose: tests `-fcommon` interaction with Windows global alignment. Key symbols/config: oversized vector-aligned type `TooLargeAlignment`, normal vector type, pointer global, and expectation that over-aligned object becomes a real `global` while ordinary cases stay `common`; integration role is common-symbol emission policy coverage; study note is common linkage cannot represent every alignment requirement.

## `sources/llvm-project/clang/test/CodeGen/mingw-long-double.c`
Purpose: compares long-double representation and ABI across MinGW32, MinGW64, and MSVC64. Key symbols/config: aggregate layout, scalar/complex long double globals, `TestLD`, `TestLDC`, varargs extraction, and helper calls `__mulxc3` vs `__muldc3`; integration role is target ABI/type-model coverage for one of the most divergent scalar types; risk/study note is Win64 MSVC treats `long double` as `double`, while GNU targets keep `x86_fp80`.

## `sources/llvm-project/clang/test/CodeGen/mips-byval-arg.c`
Purpose: checks MIPS ABI coercion for passing a small aggregate by value. Key symbols/config: `S0` with `float[3]`, caller `foo1`, callee decl `foo2`, and O32 vs N64 coerce signatures; integration role is ABI argument-lowering coverage; study note is the aggregate is exploded into register-sized pieces rather than passed as a literal struct parameter.

## `sources/llvm-project/clang/test/CodeGen/mips-clobber-reg.c`
Purpose: acceptance test for many MIPS inline-asm clobber register names. Key symbols/config: symbolic and numeric GPR names, FPU registers `$f0`..`$f31`, and MSA registers `$w0`..`$w31`; integration role is frontend parser/validation coverage for register-name spellings; study note is success is “frontend accepts the source,” not a particular IR pattern.

## `sources/llvm-project/clang/test/CodeGen/mips-constraint-regs.c`
Purpose: checks MIPS inline asm register constraints `c`, `l`, and `x`. Key symbols/config: asm blocks for general register/address, `lo`, and combined `hi/lo`, expected LLVM asm constraint strings, and nounwind attr; integration role is frontend constraint-lowering coverage; study note is output types widen appropriately (`i64` for `=x`) to model paired special registers.

## `sources/llvm-project/clang/test/CodeGen/mips-constraints-mem.c`
Purpose: validates MIPS inline asm memory constraint `R`. Key symbols/config: `lwl/lwr` sequence, `"=r"` output plus `"R"(*p)` input, and resulting `*R` memory constraint in IR; integration role is memory-operand constraint coverage; study note is this constraint is about address form legality for non-macro loads/stores.

## `sources/llvm-project/clang/test/CodeGen/mips-count-builtins.c`
Purpose: ensures MIPS count-leading/trailing-zero builtins lower with “zero is defined” semantics. Key symbols/config: `__builtin_clzs`, `__builtin_ctzs`, `__builtin_clz`, `__builtin_ctz`, `__builtin_clzll`, `__builtin_ctzll`, and LLVM `ctlz/cttz` calls with `i1 false`; integration role is builtin semantic-lowering coverage; study note is the second intrinsic operand is the key contract here.

## `sources/llvm-project/clang/test/CodeGen/mips-inline-asm-abi.c`
Purpose: checks that including top-level inline asm does not disturb the object ABI flag. Key symbols/config: emitted object header read by `llvm-readobj` and expected `EF_MIPS_ABI_O32`; integration role is object-generation/ABI-flag regression coverage; study note is the source code itself is trivial because the bug surface is object metadata.

## `sources/llvm-project/clang/test/CodeGen/mips-inline-asm-modifiers.c`
Purpose: validates MIPS inline asm operand modifiers and MSA register modifier formatting. Key symbols/config: `%D` memory operand modifier, plain `%1`, `%w0` for MSA, global array `b`, and `printf`; integration role is frontend inline-asm template substitution coverage; study note is modifier expansion affects textual asm formatting, not operand typing.

## `sources/llvm-project/clang/test/CodeGen/mips-inline-asm.c`
Purpose: basic MIPS inline-asm lowering for ordinary memory operands, `ZC`, `R`, and explicit clobbers. Key symbols/config: global `data`, functions `m`, `ZC`, `R`, and `additionalClobberedRegisters`, with expected LLVM asm constraints like `*m`, `*^ZC`, `*R`; integration role is inline-asm operand/clobber lowering coverage; risk/study note is the additional clobber test proves special accumulator names map into the IR clobber list.

## `sources/llvm-project/clang/test/CodeGen/mips-interrupt-attr.c`
Purpose: checks MIPS interrupt attribute parsing and lowering. Key symbols/config: `interrupt("vector=...")` for `sw0/sw1/hw0..hw5` plus bare `interrupt` mapping to `eic`, and resulting IR `"interrupt"="..."` attrs; integration role is target attribute lowering coverage for ISR declarations; study note is the vector string is canonicalized into a shorter attr value.

## `sources/llvm-project/clang/test/CodeGen/mips-madd4.c`
Purpose: tests instruction selection differences under `-mmadd4`/`-mno-madd4` and NaN-handling mode. Key symbols/config: `madd/msub/nmadd/nmsub` source shapes on float/double, checks for fused vs separate mul/add/sub assembly, and `-fno-honor-nans` gating negative fused forms; integration role is target feature/codegen pattern coverage; risk/study note is the non-NaN mode is required for negative fused patterns because of signed-zero/NaN semantics.

## `sources/llvm-project/clang/test/CodeGen/mips-transparent-union.c`
Purpose: verifies that transparent unions follow the calling convention of their first member on MIPS64. Key symbols/config: `union either_pointer` with `transparent_union`, `foo`, `bar`, and expected `ptr` argument instead of union-like coercion/inreg handling; integration role is ABI lowering coverage for a GNU C extension; study note is this matters because MIPS N32/N64 integer promotion rules would otherwise distort pointer passing.

## `sources/llvm-project/clang/test/CodeGen/mips-type-sizes-int128.c`
Purpose: checks target support boundary for `__int128` on MIPS ABIs. Key symbols/config: O32 compile failure with a diagnostic, N32/N64 success returning `16` from `sizeof(__int128)`; integration role is type-system/target-feature coverage; study note is the negative test is as important as the positive one here.

## `sources/llvm-project/clang/test/CodeGen/mips-type-sizes.c`
Purpose: records scalar, complex, and pointer sizes across MIPS O32/N32/N64. Key symbols/config: many `sizeof` functions over integer, FP, complex, `_Bool`, `__WCHAR_TYPE__`, and `void *`; integration role is ABI data-model coverage; study note is the standout differences are `long`, pointers, and `long double`/`long double _Complex`.

## `sources/llvm-project/clang/test/CodeGen/mips-unsigned-ext-var.c`
Purpose: checks how unsigned varargs arguments are passed into a variadic function on MIPS ABIs. Key symbols/config: `foo(int, ...)`, `va_arg(unsigned)`, caller `foo1`, and call checks showing sign-extended immediate `-32`; integration role is ABI varargs call-lowering coverage; study note is the surprising part is that the source value is unsigned but the call-side register extension still appears as sign extension.

## `sources/llvm-project/clang/test/CodeGen/mips-unsigned-extend.c`
Purpose: similar to the previous file, but for a fixed-parameter unsigned argument. Key symbols/config: `foo(unsigned)` and caller `foo1`, with checks for `i32 noundef signext`; integration role is ABI argument-attribute coverage; study note is this documents that MIPS ABI extension attributes in IR are not a simple mirror of C signedness.

## `sources/llvm-project/clang/test/CodeGen/mips-unsupported-nan.c`
Purpose: tests architecture-dependent acceptance of `-mnan=2008` vs `-mnan=legacy` and the resulting IR constants. Key symbols/config: many `-march` cases, warning text, globals initialized with `__builtin_nan("")`, and checks for legacy `snan`/`nan(payload)` vs `qnan`; integration role is frontend option validation plus APFloat constant-generation coverage; risk/study note is quiet-bit conventions differ between legacy and 2008 NaN modes.

## `sources/llvm-project/clang/test/CodeGen/mips-varargs.c`
Purpose: detailed ABI test for `va_arg` on MIPS O32/N32/N64. Key symbols/config: `test_i32`, `test_i64`, `test_ptr`, `test_v4i32`, pointer-alignment/chunk-size macros in checks, `llvm.va_start/end`, and `llvm.ptrmask` for alignment rounding; integration role is core varargs lowering coverage across ABI families; study note is promotion chunk size and max alignment differ sharply between O32 and the newer ABIs.

## `sources/llvm-project/clang/test/CodeGen/mips-vector-arg.c`
Purpose: checks how 16-byte vector arguments are passed on MIPS O32 and N64. Key symbols/config: `v4sf`, `v4i32`, functions `test_v4sf`/`test_v4i32`, and signatures coerced to integer registers with ABI-specific widths; integration role is vector ABI argument coverage; study note is vectors ride integer registers and obey ABI alignment caps instead of a distinct SIMD calling convention.

## `sources/llvm-project/clang/test/CodeGen/mips-vector-return.c`
Purpose: validates vector return conventions on MIPS. Key symbols/config: `v4sf`, `v4df`, `v4i32`, O32 `sret` for some vectors, N64 `inreg { i64, i64 }` for 16-byte vectors, and larger 32-byte vectors always via `sret`; integration role is vector ABI return coverage; study note is integer vectors and FP vectors share the same size-driven ABI threshold.

## `sources/llvm-project/clang/test/CodeGen/mips-zero-sized-struct.c`
Purpose: checks return ABI for zero-sized structs on MIPS O32/N32/N64. Key symbols/config: empty `T2`, global `T2_retval`, function `fn28`, and O32 `sret` vs N32/N64 direct `void`-like return signatures; integration role is zero-sized aggregate ABI coverage; study note is O32 treats the empty aggregate less aggressively than the newer ABIs.

## `sources/llvm-project/clang/test/CodeGen/mips16-attr.c`
Purpose: verifies `mips16`/`nomips16` function attributes in IR. Key symbols/config: `foo`, `nofoo`, and emitted attribute strings `"mips16"`/`"nomips16"`; integration role is target attribute lowering coverage; study note is parallel to the micromips attribute test.

## `sources/llvm-project/clang/test/CodeGen/mips64-class-return.cpp`
Purpose: checks N64 ABI classification of returned and passed C++ class objects. Key symbols/config: classes `B0/D0/B1/D1/D2`, globals `gd0/gd1/gd2`, return of `D0`/`D1`, and parameter passing for `D2`/`D0` as coerced in-register tuples; integration role is C++ aggregate ABI coverage on MIPS64; study note is empty-base and mixed scalar layout affect whether the IR tuple uses integer vs FP element types.

## `sources/llvm-project/clang/test/CodeGen/mips64-f128-literal.c`
Purpose: confirms that long-double literals on MIPS64 N64 lower as `fp128`. Key symbols/config: typedef `LD`, function `foo0`, and `ret fp128`; integration role is target long-double representation coverage; study note is this is a narrow literal/type-model sanity check.

## `sources/llvm-project/clang/test/CodeGen/mips64-nontrivial-return.cpp`
Purpose: verifies that a non-trivial C++ class return still uses hidden `sret` on MIPS64 N64. Key symbols/config: polymorphic base `B`, derived `D`, global `gd0`, and `foo1` returning `D` with `sret`; integration role is C++ ABI coverage for non-trivial copy/destruction cases; study note is the virtual destructor is the property forcing non-trivial return handling.
