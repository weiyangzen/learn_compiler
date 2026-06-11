## `sources/llvm-project/clang/test/CodeGen/armv7k-abi.c`
Purpose: ABI coverage for `thumbv7k-apple-watchos2.0` with `-target-abi aapcs16`; it checks datalayout, HFA handling, small-vs-large struct passing/return, and vector `va_arg` alignment. Important symbols are `HFA`, `BigHFA`, `BigStruct`, `SmallStruct*`, and `test_va_arg_vec`; dependencies are `<arm_neon.h>` and LLVM’s pointer-mask/alignment intrinsics. Integration role is Clang ARM ABI IRGen; key risks are wrong direct/indirect classification, accidental padding in VFP/HFA coercions, and broken 16-byte vararg vector alignment.

## `sources/llvm-project/clang/test/CodeGen/array-init.c`
Purpose: validates constant array initializer emission, especially visibility/linkage changes under `-fmerge-all-constants`, plus huge partially-initialized array layout. Important items are `a1/a2/a3` and the very large `big_char`, `big_char2`, `big_int` globals; the issue reference marks a regression around very large initializers. Integration-wise this is LLVM IR global emission from Clang initializers; risks are incorrect zerofill tails, wrong linkage class under constant merging, or integer-size overflow when materializing giant aggregate types.

## `sources/llvm-project/clang/test/CodeGen/array.c`
Purpose: smoke-test for local array allocation and mixed initializer lowering in ordinary functions. Symbols are `f` and `f2`, with stack arrays `a`, `b`, `c` initialized from locals and constants. Integration role is basic C initializer IRGen; study note is that this file mostly protects straightforward stack/initializer code paths rather than a specific optimizer behavior.

## `sources/llvm-project/clang/test/CodeGen/arrayderef.c`
Purpose: regression test that `&Foo->y[ix]` still emits the needed load instead of being misread as an `offsetof`-style pattern. Important symbols are `struct foo`, global `Foo[1]`, and `bar`. It sits in expression/addressing IRGen; risk is losing the base-pointer load when array-dereference syntax is near historically confusing offsetof-like forms.

## `sources/llvm-project/clang/test/CodeGen/as-secure-log-file.c`
Purpose: checks `-as-secure-log-file` output when inline asm emits `.secure_log_unique`. Important symbol is `test`, whose asm string should produce `"foobar"` in the side log file; target is `x86_64-apple-darwin`. Integration role is object emission plus side-channel logging from inline assembly; risk is dropping or misserializing secure-log directives during compilation.

## `sources/llvm-project/clang/test/CodeGen/asan-constructor.c`
Purpose: verifies ASan module constructor priority in `@llvm.global_ctors`, including the special Emscripten priority. Important configuration is `-fsanitize=address` and the wasm32 triple check prefix. Integration role is sanitizer runtime registration setup; risk is wrong ctor ordering, which can break ASan initialization relative to other globals.

## `sources/llvm-project/clang/test/CodeGen/asan-destructor-kind.cpp`
Purpose: checks option parsing and IR consequences of `-fsanitize-address-destructor={global,none}`. Important symbols are `global`, `main`, and the synthesized `asan.module_dtor`; the file also asserts frontend rejection of a bad enum value. Integration role is sanitizer option plumbing into IRGen; risks are silently accepting invalid flags or emitting/dropping the ASan dtor contrary to configuration.

## `sources/llvm-project/clang/test/CodeGen/asan-frame-pointer.cpp`
Purpose: verifies how `-mframe-pointer` propagates to synthesized ASan ctor/dtor attributes. Important configuration is `none`, `non-leaf`, and `all`; checked symbols are `asan.module_ctor` and `asan.module_dtor`. Integration role is interaction between target codegen flags and sanitizer-generated functions; risk is losing frame-pointer policy on synthesized routines.

## `sources/llvm-project/clang/test/CodeGen/asan-globals-alias.cpp`
Purpose: tests ASan/KASAN handling of aliased globals, recursive aliases, and a struct-array alias table. Important symbols are `aliased_global`, `__global_alias`, `global_alias_2`, `__global_alias_2_alias`, `joydev_ids`, and `__mod_joydev_ids_device_table`. Integration role is global instrumentation and alias preservation; risks are over-instrumenting aliases, counting aliases as separate globals, or changing alias definitions during ASan metadata generation.

## `sources/llvm-project/clang/test/CodeGen/asan-globals-gc.cpp`
Purpose: checks when ASan global registration calls are omitted under `-fsanitize-address-globals-dead-stripping`. Important configuration is the cross-product of `-fsanitize-address-globals-dead-stripping`, `-fdata-sections`, and `-fno-integrated-as` on Linux/Windows/macOS; symbol is just `global`. Integration role is ASan globals GC/comdat strategy; risk is emitting registration when dead-stripping mode expects section-based discovery instead.

## `sources/llvm-project/clang/test/CodeGen/asan-globals-odr.cpp`
Purpose: validates ODR-indicator behavior and aliasing strategy for ASan globals across flag combinations and Windows/Linux differences. Important symbols are `global`, the optional `__odr_asan_gen_*` indicator, metadata global `@0`, and optional private alias `@1`. Integration role is ASan ODR violation support in IRGen; risks are mismatching metadata shape, emitting aliases on unsupported platforms, or ignoring last-flag-wins semantics.

## `sources/llvm-project/clang/test/CodeGen/asan-globals.cpp`
Purpose: broad ASan/KASAN global instrumentation coverage including ignorelists, explicit no-sanitize attributes, dyninit tagging, sectioned globals, string literals, static locals, and ctor/dtor attributes. Important symbols are `global`, `dyn_init_global`, `attributed_global`, `disable_instrumentation_global`, `ignorelisted_global`, `sectioned_global`, `__special_global`, `static_var`, and `external_global`; config includes ignorelist files and unwind-table mode. Integration role is core sanitizer global discovery and annotation; risks are off-by-one registration counts, ignoring ignorelists, instrumenting forbidden globals, or synthesizing ctors/dtors with wrong attributes.

## `sources/llvm-project/clang/test/CodeGen/asan-no-globals-no-comdat.cpp`
Purpose: ensures Linux ASan ctor comdat placement depends on globals-GC mode even when the TU has no instrumented globals. Important symbol is synthesized `asan.module_ctor`; config toggles `-fsanitize-address-globals-dead-stripping` and assembler mode. Integration role is sanitizer linkage/comdat policy; risk is inconsistent ctor dedup behavior across empty and non-empty modules.

## `sources/llvm-project/clang/test/CodeGen/asan-static-odr.cpp`
Purpose: confirms static globals do not use ODR indicators or aliases under ASan when ODR indicators are disabled. Important symbol is `static int global` plus metadata global `@0`. Integration role is ASan global registration for internal linkage; risk is treating internal globals like externally-linkable ODR candidates.

## `sources/llvm-project/clang/test/CodeGen/asan-strings.c`
Purpose: checks how string literals are emitted under ASan on Linux vs COFF, and under `-fwritable-strings`. Important symbol is `foo` returning `"asdf"`; the checks focus on linkage (`private` vs `linkonce_odr comdat`) and constant-vs-global storage. Integration role is string-literal lowering under sanitizer instrumentation; risk is breaking COFF comdat association or misclassifying writable strings.

## `sources/llvm-project/clang/test/CodeGen/asan-use-after-return.cpp`
Purpose: verifies IR differences for `-fsanitize-address-use-after-return={runtime,always,never}`. Important symbols are `function1`, `main`, and the expected calls/loads around `__asan_option_detect_stack_use_after_return`, `__asan_stack_malloc_0`, and `__asan_stack_malloc_always_0`. Integration role is ASan stack instrumentation policy; risks are selecting the wrong runtime/always path or leaving forbidden helper references in the IR.

## `sources/llvm-project/clang/test/CodeGen/asan-use-callbacks.cpp`
Purpose: checks outlined-vs-inline ASan instrumentation for a simple load. Important symbol is `deref`; config is `-fsanitize-address-outline-instrumentation`. Integration role is sanitizer instrumentation style selection; risk is failing to emit callback helpers like `__asan_load4` when outlining is requested.

## `sources/llvm-project/clang/test/CodeGen/asm-attrs.c`
Purpose: validates memory-effect inference for inline asm based on outputs, clobbers, and volatility. Important symbols are `test_attrs`, globals `g0/g1/g2`, and attribute sets `memory(none)`, `memory(read)`, or plain `nounwind`. Integration role is inline-asm call lowering plus function attribute computation; risk is over- or under-constraining asm memory effects, which affects optimization correctness.

## `sources/llvm-project/clang/test/CodeGen/asm-call-func.c`
Purpose: checks inline asm accepting a function symbol as an immediate-like `n` operand. Important symbols are `callee` and `caller`, with expected asm `rcall $0`. Integration role is operand constraint lowering for function addresses; risk is mis-typing function references or failing to preserve required clobbers.

## `sources/llvm-project/clang/test/CodeGen/asm-cet.S`
Purpose: verifies CET/CF-protection behavior in assembly mode, including GNU property notes and `_CET_ENDBR` expansion on x86_64 and i386. Important configuration is `-fcf-protection` plus inclusion of `cet.h`; symbol is `foo`. Integration role is assembler frontend plus target feature note emission; risks are missing `.note.gnu.property`, wrong `endbr32/endbr64`, or emitting ENDBR when not requested.

## `sources/llvm-project/clang/test/CodeGen/asm-errors.c`
Purpose: regression test for invalid inline asm diagnostics and crash-report formatting. Important symbol is `test1`, whose asm contains invalid mnemonic `abc`; checks ensure the error is surfaced both in `cc1` and driver mode with bitcode. Integration role is diagnostic handling for inline asm parse failures; risk is crashes or unusable diagnostics when backend asm parsing fails.

## `sources/llvm-project/clang/test/CodeGen/asm-goto.c`
Purpose: exercises `asm goto` lowering to LLVM `callbr`, including multiple labels, outputs, tied operands, symbolic labels, and fallthrough blocks. Important symbols are `test1` through `test8`; checks cover label numbering, output tuple shapes, and hidden input ordering. Integration role is one of the most delicate inline-asm IR paths; risks are wrong label operand numbering, malformed `callbr`, or lost output values on split edges.

## `sources/llvm-project/clang/test/CodeGen/asm-goto2.c`
Purpose: more structured `asm goto` coverage with autogenerated full-IR checks, especially PHI-free spill/store behavior on fallthrough and label-split edges. Important symbols are `test0` through `test4`, which cover one/multiple outputs, repeated `asm goto`, multiple labels, and self-looping labels. Integration role is SSA/cfg construction around `callbr`; risk is storing outputs on only one successor path or generating invalid split blocks.

## `sources/llvm-project/clang/test/CodeGen/asm-inout.c`
Purpose: checks read-write operand lowering for memory, register, named alternatives, immediate truncation, MMX/vector registers, and tied constraints. Important symbols are `test1` through `test6` plus `foo`; checks focus on duplicated memory operands, explicit loads/stores around `+r`, and exact vector operand types. Integration role is constraint parsing and operand materialization; risks are wrong operand duplication, missing truncation, or type mismatches for vector register classes.

## `sources/llvm-project/clang/test/CodeGen/asm-label-inline-builtins.c`
Purpose: verifies that clang-generated `.inline` helper names stay consistent when the original declaration uses asm labels. Important symbols are `vprintf`, `__vfprintf_chk`, `__vprintf_chk`, and test function `test`; the IR should call `@__vprintfieee128.inline` and that helper should call `@__vfprintf_chkieee128`. Integration role is GNU inline emission plus asm-label name mapping; risk is mismatched caller/callee symbol names for synthesized inline bodies.

## `sources/llvm-project/clang/test/CodeGen/asm-label.c`
Purpose: tests asm labels on functions, globals, static locals, libc aliases, and interaction with builtins. Important symbols are `strerror`/`alias`, global `x`/`foo`, static `y`/`bar`, `memcpy`/`__GI_memcpy`, `lrint`, `abs`, and `sin`. Integration role is symbol naming/mangling in IR declarations and calls; study note is the explicit FIXME showing builtins like `__builtin_sin` are not redirected through asm labels.

## `sources/llvm-project/clang/test/CodeGen/asm-parser-info.S`
Purpose: sanity-check that `cc1as` uses target assembler info correctly for object generation, here via a location-sensitive `.if . - foo == 0`. Important symbol is local label `foo`. Integration role is standalone assembler behavior, not C IRGen; risk is assembler-info misconfiguration causing conditional assembly to mis-evaluate.

## `sources/llvm-project/clang/test/CodeGen/asm-reg-var-local.c`
Purpose: exercises local register variables bound to a physical register (`rsi`) across asm defs/uses and early-clobber outputs. Important symbols are `foo`, `earlyclobber`, and local `register int a asm("rsi")`. Integration role is register-variable semantics in inline asm lowering; risks are dropping the fixed-register binding or mishandling early-clobber constraints.

## `sources/llvm-project/clang/test/CodeGen/asm-unicode.S`
Purpose: checks that macro argument text is preserved and not corrupted by Unicode handling in assembly parsing/printing. Important symbol is macro `my_macro` and the `uaccess` parameter, with checks specifically proving `.if \uaccess` stays intact. Integration role is assembler lexer/printer correctness; risk is accidental character mangling in backslash-parameter substitution.

## `sources/llvm-project/clang/test/CodeGen/asm-variable.c`
Purpose: validates global register variables used to marshal arguments/results into specific x86_64 ABI registers for indirect calls, plus use of an asm-labeled global variable. Important symbols are `foo`, `foo2`, `foo3`, register-bound locals (`rax`, `rdi`...`xmm7`), and `randomvar`. Integration role is physical-register constraint lowering; risks are register class mismatches or dropping the intended call ABI mapping.

## `sources/llvm-project/clang/test/CodeGen/asm.c`
Purpose: large general inline-asm coverage file spanning module asm ordering, tied outputs, memory operands, named operands/modifiers, bitfields, x87, AVX clobbers, `asm goto`, pointer constraints, exotic constraint modifiers, and atomic-style patterns. Important symbols are `t1` through `t34`; each checks a different exact asm signature in IR. Integration role is broad regression coverage for inline asm lowering; study note is that this file is a dense reference for how Clang maps GNU asm syntax to LLVM constraint strings.

## `sources/llvm-project/clang/test/CodeGen/asm_64.c`
Purpose: simple x86_64 smoke test that raw asm strings using extended registers/subregister names `r8`-`r15` survive into IR. Important symbol is `t1`. Integration role is minimal inline-asm passthrough for 64-bit register names; risk is parser rejection or canonicalization bugs for newer register spellings.

## `sources/llvm-project/clang/test/CodeGen/asm_arm.c`
Purpose: ARM-specific inline asm coverage for clobber names, VFP/NEON brace syntax, alias register names (`a1`, `v1`, `sp/lr/pc`), and scalar/VFP register clobber lists. Important symbols are `test0`-`test6`; key check is that `{d8[],d9[]}` is literal asm text, not treated as dialect variants. Integration role is ARM target asm constraint/clobber mapping; risks are name canonicalization errors or brace parsing collisions.

## `sources/llvm-project/clang/test/CodeGen/asm_arm64.c`
Purpose: AArch64 inline asm coverage for integer/floating register constraints, `%w0` width modifiers, clobbers, and `Q` memory constraints. Important symbols are `t1`-`t6`. Integration role is AArch64 operand formatting and constraint lowering; risk is wrong register width selection or mis-lowered memory constraints.

## `sources/llvm-project/clang/test/CodeGen/asm_incbin.c`
Purpose: verifies top-level `asm(".incbin ...")` becomes module asm in emitted LLVM IR. Important setup is `split-file` creating `foo.h` and `tu.c`; checked output is `module asm ".incbin \"foo.h\""`. Integration role is translation of file-scope asm statements; risk is losing or escaping the directive incorrectly.

## `sources/llvm-project/clang/test/CodeGen/assign.c`
Purpose: checks assignment expression codegen does not introduce unnecessary reloads, including volatile C assignments. Important symbols are `f0` and `f1`, both using `y = (x = 1)`. Integration role is ordinary expression IRGen/evaluation order; risk is extra loads or incorrect volatile handling.

## `sources/llvm-project/clang/test/CodeGen/assume-aligned-and-alloc-align-attributes.c`
Purpose: validates interaction between `assume_aligned(32)` and `alloc_align(2)` on a declaration, including constant and dynamic alignments. Important symbol is `my_aligned_alloc`; functions `t0`-`t3` check call-site alignment attributes and dynamic `llvm.assume` emission. Integration role is attribute-driven pointer alignment propagation; risk is missing stronger immediate alignment or forgetting the dynamic post-call assumption.

## `sources/llvm-project/clang/test/CodeGen/async-exceptions.c`
Purpose: checks Windows SEH IR generation under `-fasync-exceptions -fms-compatibility`, including `__try/__except` lowering. Important symbol is `a`, with expected `__C_specific_handler`, `llvm.seh.try.begin/end`, `catchswitch`, `catchpad`, and `llvm.eh.exceptioncode`. Integration role is MSVC-compatible exception IRGen; risks are malformed funclets/personality use or broken control flow around async exceptions.

## `sources/llvm-project/clang/test/CodeGen/atomic-arm.c`
Purpose: validates compile-time and runtime lock-free queries across several ARM/thumb targets and hosted/freestanding-like environments. Important symbols are globals `always1/always4/always8` and functions `lock_free_1/4/8`; config varies by triple from v5/v6m to v7k. Integration role is target-specific atomic capability folding; risks are incorrect constant-folding of `__atomic_always_lock_free` or wrong fallback to `__atomic_is_lock_free`.

## `sources/llvm-project/clang/test/CodeGen/atomic-arm64.c`
Purpose: checks AArch64 lowering of `__c11_atomic_store` for scalar, pointer, 128-bit pair, and large aggregate cases. Important symbols are atomic globals `a_bool`, `a_float`, `a_pointer`, `a_pointer_pair`, `a_pointer_quad` and functions `test0`-`test4`. Integration role is atomic store IRGen with direct atomic ops vs libcall fallback; risks are wrong width selection, broken indirect aggregate passing, or missing libcall for oversized atomics.

## `sources/llvm-project/clang/test/CodeGen/atomic-ops-libcall.c`
Purpose: covers GNU/C11 atomic fetch/add/sub/etc. on an ARMv5 target, but the checked IR shown is mostly direct `atomicrmw`/`cmpxchg` lowering for supported widths and pointer arithmetic semantics. Important symbols are the many `test_*` functions and memory-order enum; `fp2a` highlights GNU builtins not scaling pointer subtraction by element size. Integration role is atomic builtin lowering semantics; study note is the file name says “libcall” but this visible subset is primarily asserting direct IR operations and post-op result reconstruction.

## `sources/llvm-project/clang/test/CodeGen/atomic-ops-load.c`
Purpose: checks boolean `__atomic_load_n` lowering preserves range/noundef metadata and truncates from byte storage. Important symbol is `test1` on external `bool t1`; target is `riscv64 -O1`. Integration role is atomic load IR emission for `_Bool`; risk is losing metadata or using an incorrect IR boolean representation.

## `sources/llvm-project/clang/test/CodeGen/atomic-ops.c`
Purpose: broad C11/GNU atomic builtin coverage, including loads/stores, `atomicrmw`, compare-exchange ordering/weakness matrices, large-struct libcalls, address spaces, volatile atomics, underalignment, min/max builtins, and PCH serialization. Important symbols are the long set `fi*`, `ff*`, `fd*`, `fp*`, `fc`, `fs*`, `lock_free`, `structAtomic*`, `failureOrder`, `generalFailureOrder`, `generalWeakness`, `EMIT_ALL_THE_THINGS`, `PR*`, and min/max tests. Integration role is core atomic IRGen semantics; risks include wrong memory-order mapping, wrong libcall/direct thresholds, pointer scaling bugs, dropped volatility/alignment, or incorrect big-atomic libcalls.

## `sources/llvm-project/clang/test/CodeGen/atomic-test-and-set.c`
Purpose: exhaustively checks `__atomic_clear` and `__atomic_test_and_set` ordering lowering on AArch64, including dynamic-order switches and odd pointer types. Important symbols are `clear_*`, `test_and_set_*`, array/incomplete/void/int cases; the file proves these intrinsics always operate on the first byte while honoring pointee alignment when known. Integration role is atomic intrinsic IR mapping; risks are invalid order selection, wrong byte-sized access alignment, or mishandling incomplete/void pointers.

## `sources/llvm-project/clang/test/CodeGen/atomic.c`
Purpose: validates legacy `__sync_*` builtin lowering, address-space atomics, and initialization/load behavior for `_Atomic` globals including long double target differences. Important symbols are `atomic`, `release_return`, `addrspace`, `force_global_uses`, and the global atomics. Integration role is older atomic builtin support and atomic global initialization; risks are wrong seq_cst/release mapping, incorrect pointer-width handling across targets, or using non-atomic initialization code paths incorrectly.

## `sources/llvm-project/clang/test/CodeGen/atomic_ops.c`
Purpose: checks compound assignment on atomics, especially cmpxchg-loop formation for multiply/divide on native and libcall targets, plus `_Atomic _Bool` loads and complex stores. Important symbols are `foo`, `bar`, `baz`, and `compound_*`; config contrasts x86_64 native atomics with `riscv32 -target-feature -a` libcall mode. Integration role is expression lowering for atomic operators; risks are selecting `atomicrmw` where a compare-exchange loop is required, or failing to route unsupported operations through `__atomic_*` libcalls.

## `sources/llvm-project/clang/test/CodeGen/atomics-inlining.c`
Purpose: target-matrix test for when `__atomic_load/__atomic_store` are inlined for small types and when arrays still use libcalls. Important symbols are globals `c1/s1/i1/ll1/a1` etc. and `test1`; target coverage spans ARM, PPC32/64, MIPS32/64, SPARC v8/v9, and NVPTX. Integration role is target-dependent atomic inlineability and ABI of libcall size arguments; risk is regressing per-target thresholds or sign/zero extension of the size parameter.

## `sources/llvm-project/clang/test/CodeGen/atomics-sema-alignment.c`
Purpose: semantic-warning coverage for misaligned or oversized atomic operations on AArch64. Important symbols are `func`, `func1`, `braz`, and the types `IntPair`, `LongStruct`, `Foo`, `ThirtyTwo`, `unaligned_int`; checks are compile-time warnings only. Integration role is frontend diagnostics before IRGen; study note is that some cases warn for alignment mismatch while large 32-byte atomics warn for exceeding lock-free size.

## `sources/llvm-project/clang/test/CodeGen/attr-alwaysinline.cpp`
Purpose: checks statement attribute `[[clang::always_inline]]` on calls/expressions/loops causes IR call sites to carry `alwaysinline`, while `[[gnu::always_inline]]` in the shown contexts does not. Important symbols are `foo`, `func`, `bar`, `f`, `g`, and `operator==`. Integration role is statement-attribute lowering to call-site attributes; risk is attaching the attribute too broadly or not propagating it through nested expression forms.

## `sources/llvm-project/clang/test/CodeGen/attr-arm-sve-vector-bits-bitcast.c`
Purpose: validates fixed-length SVE (`arm_sve_vector_bits(N)`) fields inside structs and their conversion to/from scalable SVE values across different VLs. Important symbols are fixed typedefs, `struct_*`, and `read_*/write_*` for `int64`, `float64`, `bfloat16`, and `bool`; dependencies are `<arm_sve.h>` plus LLVM vector insert/extract and svbool bitcasts. Integration role is ABI/storage lowering for fixed-length SVE aggregates; risks are wrong field offsets as `N` changes, wrong fixed/scalable conversion intrinsic, or incorrect bool packing.

## `sources/llvm-project/clang/test/CodeGen/attr-arm-sve-vector-bits-call.c`
Purpose: checks calling/return compatibility between sizeless SVE types and fixed-length SVE types, and mixed `svsel` use across fixed/scalable operands. Important symbols are `sizeless_callee/caller`, `fixed_callee/caller`, and `call_*_{ff,fs,ss}`. Integration role is type compatibility and call ABI between VLST and VLAT forms; risks are spurious coercions, wrong predicate conversion from `svbool_t`, or call signature mismatches.

## `sources/llvm-project/clang/test/CodeGen/attr-arm-sve-vector-bits-cast.c`
Purpose: covers direct casts between fixed-length SVE, scalable SVE, and GNU fixed vectors. Important symbols are `to_/from_sv*`, `lax_cast`, and GNU vector bridges `to_svint32_t__from_gnu_int32_t` etc. Integration role is type conversion and ABI representation; risks are illegal reinterpretation, missing bitcasts, or incorrect by-value/sret handling when crossing into ordinary fixed GNU vector types.

## `sources/llvm-project/clang/test/CodeGen/attr-arm-sve-vector-bits-codegen.c`
Purpose: end-to-end codegen test using fixed-length SVE globals, pointers, arrays, and arithmetic mixed with scalable SVE builtins. Important symbols are globals `global_pred/global_vec` and functions `foo`, `test_ptr_to_global`, `array_arg`, `address_of_array_idx`, `test_cast`. Integration role is practical expression IRGen for fixed-length SVE storage plus scalable builtin use; risks are bad load/store representation, pointer decay mistakes, or incorrect predicate/value conversion around builtin calls.

## `sources/llvm-project/clang/test/CodeGen/attr-arm-sve-vector-bits-globals.c`
Purpose: verifies global read/write lowering for fixed-length SVE globals across different vector lengths. Important symbols are globals `global_i64`, `global_bf16`, `global_bool` and accessors `write_*`/`read_*`; dependencies are `<arm_sve.h>` and vector extract/insert intrinsics. Integration role is global variable storage ABI for fixed-length SVE; risk is incorrect element count/alignment for the backing fixed vector, especially for packed predicate storage.

## `sources/llvm-project/clang/test/CodeGen/attr-arm-sve-vector-bits-types.c`
Purpose: type-layout matrix for all fixed-length SVE integer, unsigned, float, bfloat16, and bool types inside structs, unions, globals, arrays, and locals across multiple VLs and ILP32. Important symbols are the many `fixed_*` typedefs, generated `struct_*`/`union_*`, globals, arrays, and `f()`. Integration role is foundational type lowering and alignment; this is the reference file for how `arm_sve_vector_bits(N)` maps to ordinary fixed LLVM vector storage, with `svbool_t` backing storage as byte vectors.

## `sources/llvm-project/clang/test/CodeGen/attr-availability-aligned-versions.c`
Purpose: checks whether availability annotations lead to normal declarations or `extern_weak` depending on target OS version relative to introduced versions 19/26/27. Important symbols are `f0`, `f1`, `f2`, and `test`; target matrix includes iOS/tvOS/watchOS 26 and an older iOS 18 case. Integration role is availability-driven linkage lowering; risk is overusing `extern_weak` once deployment target is new enough.

## `sources/llvm-project/clang/test/CodeGen/attr-availability-visionos.c`
Purpose: verifies `__builtin_available(visionOS 1.2, *)` lowers to the correct `__isPlatformVersionAtLeast` runtime probe. Important symbol is `introduced_1_1` and caller `use`; target is `arm64-apple-xros1`. Integration role is availability checking codegen for visionOS; risk is wrong platform ID or version tuple in the runtime helper call.

## `sources/llvm-project/clang/test/CodeGen/attr-availability.c`
Purpose: classic availability test for macOS deployment targets 10.4/10.5/10.6, distinguishing defined functions from declarations that should become `extern_weak`. Important symbols are `f0`, `f1`, `f2`, `f3`, and `test`. Integration role is deployment-target-aware linkage lowering; risk is treating available declarations as weak or vice versa.

## `sources/llvm-project/clang/test/CodeGen/attr-btf_tag-dicomposite-2.c`
Purpose: negative coverage showing forward-declared tagged composite types do not necessarily produce visible `annotations` in the checked IR for the use site shown. Important symbols are tagged `struct t1` and `foo`. Integration role is BTF debug-info annotation emission boundaries; study note is that this file complements the positive composite tests by showing absence of annotations in this specific incomplete-type pattern.

## `sources/llvm-project/clang/test/CodeGen/attr-btf_tag-dicomposite.c`
Purpose: positive debug-info test for `btf_decl_tag` on struct declarations/definitions, including tags split across forward declarations and trailing definition attributes. Important symbols are `t1`-`t4` and `foo`-`foo4`; checks focus on `!DICompositeType(... annotations: ...)`. Integration role is DWARF/BTF metadata attachment on composite types; risks are losing merged tags across separate declarations or attaching them to the wrong definition site.

## `sources/llvm-project/clang/test/CodeGen/attr-btf_tag-diglobalvariable.c`
Purpose: checks `btf_decl_tag` propagation onto `DIGlobalVariable` metadata for defined globals, including tags distributed between `extern` and definition. Important symbols are `g1`-`g4`. Integration role is debug metadata emission for globals; risk is only honoring tags on one declaration or dropping merged annotations at the definition.

## `sources/llvm-project/clang/test/CodeGen/attr-btf_tag-disubprogram-callsite.c`
Purpose: ensures function declaration tags appear on `DISubprogram` metadata even when only used via a callsite in optimized IR. Important symbols are tagged extern `foo` and caller `foo2`. Integration role is debug metadata retention through optimization-oriented emission; risk is call-only declarations losing their BTF annotations.

## `sources/llvm-project/clang/test/CodeGen/attr-btf_tag-disubprogram.c`
Purpose: checks `btf_decl_tag` on function definitions, including cases where tags are spread across prototype and definition declarations. Important symbols are `foo`, `foo2`, `foo3`, `foo4`. Integration role is `DISubprogram` annotation merging; risk is only keeping tags from the definition or only from the first prototype.

## `sources/llvm-project/clang/test/CodeGen/attr-btf_tag-field.c`
Purpose: validates `btf_decl_tag` on ordinary and bitfield struct members. Important symbols are `struct t1::a`, `struct t2::b`, and functions `foo`, `foo2`; checks target `!DIDerivedType(... annotations: ...)`. Integration role is field-level debug info; risk is missing annotations on bitfields or normal members.

## `sources/llvm-project/clang/test/CodeGen/attr-btf_tag-parameter.c`
Purpose: checks parameter-level `btf_decl_tag` becomes `DILocalVariable.annotations`. Important symbols are `struct t1`, function `foo`, and parameter `arg`. Integration role is debug metadata on formal parameters; risk is attaching tags to the pointee type instead of the parameter variable.

## `sources/llvm-project/clang/test/CodeGen/attr-callback.c`
Purpose: verifies lowering of the `callback` attribute into LLVM `!callback` metadata with positional and placeholder (`__`) forms. Important symbols are `no_args`, `args_1`, `args_2a/b`, `args_3a/b`, and metadata nodes `cid0`-`cid3`. Integration role is frontend-to-LLVM contract metadata for callback-aware optimizations/analysis; risk is wrong argument-index encoding or inconsistent named-vs-positional attribute parsing.

## `sources/llvm-project/clang/test/CodeGen/attr-cleanup.c`
Purpose: checks `cleanup` attribute execution ordering in nested `for` loops, with different CFG shape in C89 vs C99. Important symbols are `g`, `test_nested_for_loop_cleanup`, and `cleaner`. Integration role is scope-exit cleanup emission; risk is placing cleanup after subsequent statements or on the wrong loop-exit edge.

## `sources/llvm-project/clang/test/CodeGen/attr-coldhot.c`
Purpose: verifies `__cold__` marks functions `cold` and also drives size-oriented optimization attributes: `optnone` at `-O0`, `optsize` when optimized but LLVM passes are disabled. Important symbol is `test1`. Integration role is attribute lowering from semantic attributes to LLVM function attrs; risk is forgetting the size-optimization side effect of `cold`.
