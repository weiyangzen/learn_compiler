## `sources/llvm-project/clang/test/Sema/attr-target-mv.c`
Purpose: x86 function multiversioning semantic test for `__attribute__((target(...)))` under `-triple x86_64-linux-gnu`. Important symbols are families like `no_default`, `has_def`, `redecl*`, `redef*`, `mv_after_use`, overload/attribute-mixing cases, and unsupported FMV feature `sha`. Integration role: locks Clang Sema rules for default-version requirements, prototype enforcement, redeclaration identity, first-use restrictions, calling-convention/return-type consistency, and incompatibilities with `overloadable` / `no_caller_saved_registers`; risk/study note: many cases depend on declaration ordering, so this is a good map of the FMV state machine rather than codegen behavior.

## `sources/llvm-project/clang/test/Sema/attr-target-riscv.c`
Purpose: RISC-V-specific parsing/validation for `target("arch=...")`. Key cases cover redefinition across `rv64g` vs `rv64gc` and malformed feature spellings like `arch=+notafeature`, `arch=+zba,zbb`, `arch=zba`. Integration role: ensures the RISC-V target parser rejects unsupported feature syntax by warning-and-ignoring rather than silently accepting; study note: this file is about attribute-string normalization/validation, not successful multiversion dispatch.

## `sources/llvm-project/clang/test/Sema/attr-target-unsupported.c`
Purpose: verifies Clang rejects target multiversioning on unsupported backends (`mips-linux-gnu`). Symbols `foo` and `bar` exercise both multi-version pairs and lone `default` declarations. Integration role: guards target capability checks before FMV machinery proceeds; risk: regression here would incorrectly enable partial FMV semantics on unsupported architectures.

## `sources/llvm-project/clang/test/Sema/attr-target-version-unsupported.c`
Purpose: checks that `target_version` is unknown on x86_64 and ignored with a warning. Single symbol `foo` isolates attribute recognition. Integration role: distinguishes AArch64-only `target_version` support from generic attribute parsing; study note: useful boundary test between front-end attribute tables and per-target enablement.

## `sources/llvm-project/clang/test/Sema/attr-target-version.c`
Purpose: AArch64 `target_version(...)` multiversioning test suite. Important coverage includes duplicate/default redefinitions (`dup*`), mixing `target_version` with plain `target`, canonicalization-sensitive redecls (`one`), `main` prohibition, default-version placement flexibility, unsupported strings/priority syntax, prototype/calling-convention/return-type validation, and first-use-before-versioning (`def`). Integration role: defines Sema behavior for AArch64 feature-version strings and priority parsing; risk/study note: ordering and exact attribute spelling matter, and this file shows where Clang treats strings as semantically identical vs textually distinct.

## `sources/llvm-project/clang/test/Sema/attr-target.c`
Purpose: generic `target` attribute parser test across x86_64, AArch64, ARM, PowerPC, and fallback targets via multiple `RUN` lines and preprocessor branches. Important symbols are repetitive probes like `foo`, `bar`, `baz`, `walrus`, `meow`, `oak_tree`, etc., covering empty arg lists, supported keys (`arch`, `cpu`, `tune`, branch-protection), duplicate keys, unknown CPUs/features, and x86 baseline strings. Integration role: captures per-target accepted syntax and warning policy; study note: comments marked `FIXME` identify known parser gaps, especially in AArch64 feature validation.

## `sources/llvm-project/clang/test/Sema/attr-tls_model.c`
Purpose: validates `tls_model` attribute placement and argument parsing. Key cases distinguish illegal use on functions/non-TLS vars (`f`, `x`) from legal use on `static __thread int y`, plus bad arity, non-string literals, and invalid model names. Integration role: protects attribute application and string-enum validation for ELF TLS models; risk: repeated redeclarations of `y` intentionally stack diagnostics.

## `sources/llvm-project/clang/test/Sema/attr-type-safety.c`
Purpose: tests Clang’s type-safety/tagging attributes used for MPI-style APIs: `type_tag_for_datatype` and `pointer_with_type_tag`. Important symbols are malformed tag declarations `datatype_wrong*`, valid tags `A_tag/B_tag/C_tag/D_tag`, and function annotations `wrong1`-`wrong6`, `A_func`, `C_func`. Integration role: exercises attribute argument shape, bounds checking on parameter indices, and type lookup; study note: this is pure semantic metadata validation, not runtime safety instrumentation.

## `sources/llvm-project/clang/test/Sema/attr-unavailable-message.c`
Purpose: verifies `unavailable`/`deprecated` diagnostics and custom messages. Symbols `foo`, `dfoo`, `bar`, `quux*`, `unavail`, and enums `foo`/`fee` cover message arity, string literal requirements, use-site diagnostics, suppression inside unavailable functions, and enum constant/type propagation. Integration role: locks note/error wording and propagation from declarations to references; risk: enum-level unavailability causes both type and enumerator diagnostics.

## `sources/llvm-project/clang/test/Sema/attr-uninitialized.c`
Purpose: checks GNU `uninitialized` attribute restrictions. `good` shows the intended local-variable use; `bad` and global/function/parameter/struct examples ensure wrong placements warn and extra arguments error. Integration role: validates that the attribute is narrowly scoped to eligible local variables; study note: warnings dominate here because many invalid placements are syntactically attachable but semantically ignored.

## `sources/llvm-project/clang/test/Sema/attr-unknown.c`
Purpose: baseline unknown-attribute warning test under `-Wattributes`. Variables/functions `x` and `z` use bogus attributes `foobar` and `bogusattr`. Integration role: ensures unrecognized attributes degrade to warnings rather than hard failures.

## `sources/llvm-project/clang/test/Sema/attr-unused.c`
Purpose: tests `unused` semantics together with `-Wunused` and `-Wused-but-marked-unused`. Important symbols cover unused variables/types/structs (`Int_unused`, `Test0_unused`) and parameters (`f3`-`f6`), including “marked unused but was used” warnings. Integration role: couples attribute handling with later diagnostic passes; study note: this file is about warning suppression correctness, not attribute parsing alone.

## `sources/llvm-project/clang/test/Sema/attr-used.c`
Purpose: validates `used` attribute placement on declarations and definitions. `l0/l1` show it is ignored on non-definitions, struct `s` and local `b` show invalid targets, while global `a` and static function `f0` are accepted. Integration role: protects emission-related attribute applicability before IR generation.

## `sources/llvm-project/clang/test/Sema/attr-visibility.c`
Purpose: Darwin visibility/type_visibility semantic test. Important symbols cover legal visibilities (`test0`-`test2`), unsupported `protected`, mismatched redeclarations for structs/vars/functions (`test4`-`test7`), ignored typedef visibility, wrong target for `type_visibility`, non-string attribute arg, and pragma-applied visibility. Integration role: ensures declaration merging preserves visibility invariants; risk/study note: several diagnostics rely on earlier declaration notes.

## `sources/llvm-project/clang/test/Sema/attr-warning.c`
Purpose: tests GNU `warning("msg")` function attribute. Important cases: arity errors, bad placement on parameters/statements, non-string arg, duplicate declarations, incompatibility with `error("...")`, and the rule that the attribute must appear on the first declaration (`foo`). Integration role: preserves front-end declaration-merging policy for warning attributes.

## `sources/llvm-project/clang/test/Sema/attr-wasm.c`
Purpose: WebAssembly import metadata semantic test for `import_name` and `import_module`. Key symbols exercise missing/extra args, invalid use on variables, redeclaration mismatch warnings (`name_z`, `module_z`), and combined use on `both`. Integration role: guards ABI-relevant Wasm import annotations at the Sema layer.

## `sources/llvm-project/clang/test/Sema/attr-weak.c`
Purpose: checks `weak` and `weak_import` applicability and linkage constraints. Important symbols include extern vs definition placement (`f0/g0/g1/g2/g3/g4/g5`), invalid struct targets, internal-linkage rejection (`f`, `x`, `pr14946_*`), and retroactive weak_import on already-defined globals (`C`, `C2`). Integration role: keeps ELF/Mach-O weak linkage attributes from attaching to impossible linkage states.

## `sources/llvm-project/clang/test/Sema/attr-x86-interrupt.c`
Purpose: validates x86/x86-64 `interrupt` function signature rules across Linux/Windows and x32. Important symbols `foo1`-`foo8` cover return type, parameter count/type, architecture-specific second-parameter integer width, and direct-call prohibition in `main`. Integration role: enforces ABI-shape restrictions for ISR functions before codegen; study note: `_LP64` / `__x86_64__` branches encode exact ABI-dependent expected types.

## `sources/llvm-project/clang/test/Sema/auto-type.c`
Purpose: comprehensive `__auto_type` semantics test in C11 mode. Important cases include extension warnings, self-reference (`e`), forbidden positions (struct member, function return, K&R parameter), multi-declarator type mismatch (`f/g`), bit-field initializer rejection, qualifier propagation/`_Atomic` behavior, `_Generic` interactions, and invalid array/initializer-list uses. Integration role: defines GNU-style deduced-type behavior in C Sema; risk/study note: several assertions pin canonical type formation, not just diagnosis presence.

## `sources/llvm-project/clang/test/Sema/avr-flash.c`
Purpose: AVR address-space keyword test for `__flash`. `a0` is the supported case; `__flash1`-`__flash5` are rejected as unknown type names on the selected CPU. Integration role: documents available AVR named address spaces and current diagnostic quality; note the comment explicitly marks a desired better target-specific error for `__flash5`.

## `sources/llvm-project/clang/test/Sema/avr-interript-signal-attr.c`
Purpose: AVR-specific `interrupt` and `signal` attribute validation. Important symbols show wrong target kinds, bad arity, non-void returns, unexpected parameters, and accepted empty/K&R-style declarations (`fooe`-`fooh`). Integration role: encodes AVR ISR signature policy distinct from x86’s stricter ABI rules.

## `sources/llvm-project/clang/test/Sema/avr-size-align.c`
Purpose: ABI conformance assertions for AVR scalar sizes and alignments. The file consists entirely of `_Static_assert`s over `sizeof`, `_Alignof`, and `__alignof` for integer and floating types. Integration role: acts as a front-end ABI contract test with no diagnostics expected.

## `sources/llvm-project/clang/test/Sema/big-endian-neon-initializers.c`
Purpose: warns about direct vector initializers for NEON intrinsic types on big-endian ARM/AArch64. It includes `<arm_neon.h>` and contrasts intrinsic typedefs (`int32x4_t`, `float32x2_t`, etc.) with a plain vector type `v4si` that should not warn. Integration role: protects a subtle ABI/data-layout hazard where NEON lane order and C initializer semantics diverge on big-endian targets.

## `sources/llvm-project/clang/test/Sema/bitfield-layout.c`
Purpose: cross-target struct/union bit-field layout regression suite with Microsoft-ABI padding warnings in one run. Important machinery is `CHECK_SIZE/ALIGN/OFFSET` plus many structs `a`-`g14` exploring zero-width fields, `packed`, explicit `aligned`, large objects, anonymous fields, target-specific layout branches, and `__ORBIS__` differences. Integration role: anchors ABI layout decisions in Sema/AST record layout; study note: comments `#a2x` etc. support precise `checkms` note matching.

## `sources/llvm-project/clang/test/Sema/bitfield-layout_1.c`
Purpose: additional packing/`#pragma pack` bit-field layout coverage. Symbols `s0`-`s21` vary `packed`, `aligned`, pragma pack levels, field widths, and scalar fields, with `CHECK_SIZE` enforcing exact object size. Integration role: complements `bitfield-layout.c` by stressing pragma-driven packing interactions rather than generic ABI defaults.

## `sources/llvm-project/clang/test/Sema/bitfield-promote.c`
Purpose: no-diagnostics test for integer promotions of ordinary bit-fields. It uses `__typeof__` declarations to assert promoted result types for arithmetic on unsigned, enum, and wide unsigned-long-long bit-fields. Integration role: locks C usual arithmetic conversion behavior for bit-field expressions.

## `sources/llvm-project/clang/test/Sema/bitfield.c`
Purpose: general bit-field semantic diagnostics and promotion behavior. Important coverage includes negative/too-large widths, non-integer width expressions, incomplete enum type use, zero-width named fields, non-integral bit-field types, `sizeof` on bit-field designators, promotion checks via typedef aliasing, and an undeclared-function ICE in a width expression. Integration role: this is the core correctness net for bit-field parsing, typing, and expression treatment; risk: comments mark known FIXME behavior around assignment/increment result types.

## `sources/llvm-project/clang/test/Sema/bitint-bitfield-promote.c`
Purpose: C23 `_BitInt` bit-field promotion test motivated by GH87641. Struct `S` covers various signed/unsigned precisions and widths; struct `T` asserts width cannot exceed `_BitInt` precision; `_Generic` static assertions verify unary `+` preserves the bit-precise type rather than promoting to `int`. Integration role: preserves new C23 typing rules in expression semantics.

## `sources/llvm-project/clang/test/Sema/bittest-intrinsics.c`
Purpose: target-gated MSVC `_bittest*` intrinsic availability test across x86, x64, ARM, and AArch64 Windows triples. Key functions `x86`, `x64`, and `arm` distinguish supported families and acquisition/release/nf variants. Integration role: checks `<intrin.h>` builtin mapping against target feature tables; study note: host architecture fully determines which names are rejected at Sema time.

## `sources/llvm-project/clang/test/Sema/bitwise-op-parentheses.c`
Purpose: warning/fix-it test for `-Wbitwise-op-parentheses`. Function `bitwise_op_parentheses` enumerates `&`/`^`/`|` precedence mixes and pairs them with `CHECK` fix-it expectations. Integration role: ties parser precedence diagnostics to exact machine-readable edits.

## `sources/llvm-project/clang/test/Sema/block-args.c`
Purpose: Blocks parameter parsing and call-arity test under `-fblocks`. Important symbols include unnamed/duplicate parameters in literals, direct block invocations, explicit varargs acceptance, omitted parameter-name extension warnings in `f0`, malformed parameter syntax in `test4`, VLA parameter capture in `test5`, and array-typedef argument passing in `test6`. Integration role: covers function-like parsing rules specific to block literals.

## `sources/llvm-project/clang/test/Sema/block-call.c`
Purpose: block pointer compatibility and invocation diagnostics. Important symbols test conversion compatibility among `FP`, `IFP`, `II`, const-qualified return types, nested block parameter types, illegal integer-to-block conversions, and arity mismatches in `blah`. Integration role: ensures Clang’s block-pointer type system is stricter than ordinary function-pointer compatibility where intended.

## `sources/llvm-project/clang/test/Sema/block-explicit-noreturn-type.c`
Purpose: verifies that an explicitly-typed block must use a consistent return type across control paths. The single block in `f0` returns `float`, then incorrectly `double` and `SHORT`. Integration role: focused test for block literal return-type inference/conflict reporting.

## `sources/llvm-project/clang/test/Sema/block-labels.c`
Purpose: checks label scoping with nested blocks. Functions `a`, `b`, `d`, and `c` show that labels inside blocks are distinct scopes and that outer gotos cannot target block-local labels. Integration role: guards control-flow scope rules during block semantic analysis.

## `sources/llvm-project/clang/test/Sema/block-literal.c`
Purpose: general block literal syntax/capture test. Important areas: truthiness of block literals, assignments to block variables, capture-by-copy vs required `__block` mutability, illegal `break`/`continue`/`goto` escaping from blocks, nested calls, global constant blocks, and typedef-based block APIs (`I`, `takeblock`, `takeintint`). Integration role: broad regression net for block construction and capture semantics.

## `sources/llvm-project/clang/test/Sema/block-misc.c`
Purpose: wide-ranging block semantic edge-case suite. Important coverage includes comparisons/conversions to `void *`, invalid non-function block pointer types, labels/case/break misuse across block boundaries, constant-initializer analysis for nested blocks, `__block` storage restrictions, conditional-operator type merges with block/function pointers, VLA/array capture bans, and jump-over-`__block` setup. Integration role: catches many non-obvious interactions between blocks and ordinary C/C++ semantics; study note: this file is especially useful for understanding lifetime and control-flow restrictions.

## `sources/llvm-project/clang/test/Sema/block-printf-attribute-1.c`
Purpose: format-attribute validation on blocks. Important symbols `b`, `z`, and `vprintf_scanf` cover bad format index selection, call-site format warnings, and coexistence of multiple format attributes (`printf` + `scanf`) on a block type/literal pair. Integration role: ensures attribute metadata attaches to block signatures just like functions.

## `sources/llvm-project/clang/test/Sema/block-return-1.c`
Purpose: checks that a non-void-inferred block returning `1` on one path must return a value on all paths. Single function `foo` isolates the diagnostic. Integration role: minimal control-flow completeness test for block return inference.

## `sources/llvm-project/clang/test/Sema/block-return-2.c`
Purpose: validates `noreturn` on a block literal. The block in `foo` is marked `noreturn` but falls through, triggering the expected error. Integration role: small attribute/CFG consistency test for blocks.

## `sources/llvm-project/clang/test/Sema/block-return-3.c`
Purpose: checks that an explicitly non-void block type `^ int (void)` must return a value. Integration role: simplest explicit-return-type completeness test for block literals.

## `sources/llvm-project/clang/test/Sema/block-return.c`
Purpose: comprehensive block return-type and lifetime test. Important coverage includes inferred-type mismatches (`X`, `Y`, `A`, `B`), block/function-pointer compatibility, nested capture use, returning stack blocks involving `__block` storage (`foo5`), illegal array-returning block syntax, `noreturn` misuse, const return types, and enum return compatibility. Integration role: central regression suite for block return inference and escaping analysis; risk: several diagnostics depend on subtle inferred result-type selection.

## `sources/llvm-project/clang/test/Sema/block-sentinel-attribute.c`
Purpose: tests `sentinel` attribute support on variadic block types and calls. Symbols `b`, `z`, `y`, and `bbad` cover invalid non-variadic placement, parameterized sentinel offsets, and call-site missing-sentinel warnings. Integration role: mirrors function sentinel behavior for blocks.

## `sources/llvm-project/clang/test/Sema/block-storageclass.c`
Purpose: simple positive test for `__block` local storage. `main` mutates `__block` locals and supplies `_Block_byref_release`. Integration role: sanity check that standard byref block rewriting setup passes Sema with no diagnostics.

## `sources/llvm-project/clang/test/Sema/bool-compare.c`
Purpose: warning test for comparisons involving boolean-valued subexpressions and chained comparisons. Function `f` enumerates many operator/constant combinations, expecting tautology/contradiction warnings and hard errors for expressions like `a>y<z` or `z<a>y`. Integration role: stabilizes warning heuristics for boolean comparison misuse while avoiding false positives for genuinely integer-valued expressions.

## `sources/llvm-project/clang/test/Sema/bpf-attr-bpf-fastcall.c`
Purpose: BPF attribute applicability test for `bpf_fastcall`. `var` is an invalid target, `func_invalid` has illegal args, and `ptr1/ptr2` show blockless pointer assignment remains compatible. Integration role: protects the attribute’s scope to functions/function pointers without affecting ordinary type compatibility.

## `sources/llvm-project/clang/test/Sema/bpf-attr-preserve-access-index.c`
Purpose: C-mode BPF `preserve_access_index` attribute validation. Important symbols include valid tagged structs/unions (`t1`, `t2`, `t4`), bad-arity form `__err_reloc__`, invalid applications to vars/types/qualifiers, and access expressions in `valid3/valid4`. Integration role: anchors BPF CO-RE metadata eligibility to record types only; study note: direct member access shape matters for later relocation generation.

## `sources/llvm-project/clang/test/Sema/bpf-attr-preserve-access-index.cpp`
Purpose: C++ behavior check for `preserve_access_index` on BPF. Struct `t1` with the attribute is expected to warn that it is ignored. Integration role: documents current language-mode limitation.

## `sources/llvm-project/clang/test/Sema/bpf-attr-preserve-static-offset-warns-nonbpf.c`
Purpose: non-BPF warning behavior for `preserve_static_offset`. Macros attach it to a struct and union, both yielding unknown-attribute warnings. Integration role: distinguishes target-specific attribute registration from generic parsing.

## `sources/llvm-project/clang/test/Sema/bpf-attr-preserve-static-offset-warns.c`
Purpose: BPF-side applicability test for `preserve_static_offset`. Valid cases are record declarations (`foo`, `quux`, `doug`); invalid cases include typedefs, fields, vars, functions, params, locals, and attribute arguments (`buz`). Integration role: defines exact legal attachment points for static-offset preservation metadata.

## `sources/llvm-project/clang/test/Sema/bpf-attr-preserve-static-offset.c`
Purpose: AST-dump propagation test for `preserve_static_offset`. Struct `foo` and union `bar` are checked with `FileCheck` to ensure the attribute is present on records and propagated to inline/anonymous subrecords as intended. Integration role: this is about AST shape, not diagnostics.

## `sources/llvm-project/clang/test/Sema/break-continue-cond.c`
Purpose: verifies `break`/`continue` inside GNU statement expressions used in loop/switch headers obey the surrounding control-flow rules. Functions `err`, `in_outer_loop`, and `in_outer_switch` compare illegal top-level uses against cases nested inside an enclosing loop or switch, with extra C++ range-for coverage. Integration role: protects parser/Sema interaction for statement expressions in condition/init/increment positions.

## `sources/llvm-project/clang/test/Sema/builtin-align.c`
Purpose: semantic test for `__builtin_align_up`, `__builtin_align_down`, and `__builtin_is_aligned`. Important coverage includes first/second argument typing, ignored-result warnings, result type preservation/decay, constant-evaluated alignment constraints, range/power-of-two checks, and invalid function/function-pointer operands. Integration role: defines these builtins’ type rules and constexpr behavior; study note: same source is reused via macros to check both pointer/integer-returning and `_Bool` forms.

## `sources/llvm-project/clang/test/Sema/builtin-alloca-with-align.c`
Purpose: validates `__builtin_alloca_with_align` argument typing and alignment constraints. Cases cover negative/non-power-of-two/non-constant/too-small alignment, wrong first-arg type, extra arguments, and a warning when `__alignof__` bytes are mistakenly supplied instead of bits. Integration role: front-end enforcement for a stack-allocation builtin with target-sensitive minimum alignment.

## `sources/llvm-project/clang/test/Sema/builtin-allow-runtime-check.c`
Purpose: tests `__builtin_allow_runtime_check` arity, string-literal requirement, and integer return type. `main` exercises too few/many args, non-literal arguments, successful literal uses, and an invalid assignment to `const char *`. Integration role: protects strict frontend-only contract for a control builtin.

## `sources/llvm-project/clang/test/Sema/builtin-allow-sanitize-check.c`
Purpose: validates `__builtin_allow_sanitize_check` names and signature. It checks missing args, non-literal args, unsupported sanitizer names, accepted known names, and `__has_builtin` availability. Integration role: ensures sanitizer-name parsing is explicit and target-independent.

## `sources/llvm-project/clang/test/Sema/builtin-amdgcn-atomic-inc-dec-failure.cpp`
Purpose: HIP host/device separation test for AMDGCN atomic inc/dec builtins. `test_host` intentionally references device-only builtins from host compilation and expects host errors while device mode is clean. Integration role: protects builtin host/device annotations in HIP overload resolution.

## `sources/llvm-project/clang/test/Sema/builtin-amdgcn-fence-failure.cpp`
Purpose: checks invalid synchronization-scope string handling for `__builtin_amdgcn_fence`. Single function passes `"foobar"` and `FileCheck`s the emitted error text. Integration role: small parser/diagnostic guard for AMDGCN builtin scope validation.

## `sources/llvm-project/clang/test/Sema/builtin-assume-aligned-downgrade.c`
Purpose: regression test that non-pointer first arguments to `__builtin_assume_aligned` remain hard errors even under relaxed conversion warnings. Symbols `a`, `b`, `y` cover integer inputs. Integration role: prevents diagnostic downgrading on a safety-critical builtin precondition.

## `sources/llvm-project/clang/test/Sema/builtin-assume-aligned.c`
Purpose: broad test for `__builtin_assume_aligned` and `assume_aligned` attribute. Important coverage includes valid 2/3-arg uses, power-of-two and constant-integer checks, size_t-width-dependent warning thresholds, function-pointer acceptance/rejection, array decay, attribute applicability to pointer-returning functions only, and attribute arity rules. Integration role: defines both expression builtin and declaration attribute contracts.

## `sources/llvm-project/clang/test/Sema/builtin-assume-separate-storage.c`
Purpose: validates `__builtin_assume_separate_storage` pointer-only arguments and notes unconditional evaluation of arguments. `nonconst()` is used to ensure no false side-effect warnings, while integer arguments error. Integration role: semantic contract test for aliasing assumptions.

## `sources/llvm-project/clang/test/Sema/builtin-assume.c`
Purpose: checks `__builtin_assume` / MSVC `__assume` side-effect filtering and constant-expression behavior. Key symbols `nonconst`, `isconst`, `ispure`, and `foo` show that pure/const calls are allowed but increment or non-const calls warn as ignored assumptions; the `sizeof` VLA case also tests expression handling. Integration role: stabilizes diagnostics around optimizer-hint builtins.

## `sources/llvm-project/clang/test/Sema/builtin-bpf-btf-type-id.c`
Purpose: BPF builtin type-id argument validation for `__builtin_btf_type_id`. It checks constant second-arg requirements, arity, and successful use on aggregate expressions, pointers, and array elements. Integration role: front-end gate for BTF metadata queries.

## `sources/llvm-project/clang/test/Sema/builtin-classify-type.c`
Purpose: no-diagnostics test for `__builtin_classify_type`. It defines an enum mirroring GCC type classes and uses array-size assertions over scalars, pointers, records, unions, arrays, blocks, vectors, atomics, complexes, and `_BitInt`; `n` captures classification of a block pointer. Integration role: ensures Clang’s builtin classification matches intended GCC-compatible categories.

## `sources/llvm-project/clang/test/Sema/builtin-clear_cache.c`
Purpose: verifies a user declaration of `__clear_cache(void*, void*)` is accepted on ARM/AArch64. There are no diagnostics. Integration role: sanity check for reserved builtin-name interoperability with explicit declarations.

## `sources/llvm-project/clang/test/Sema/builtin-counted-by-ref.c`
Purpose: extensive semantic test for `__builtin_counted_by_ref` with `counted_by` flexible-array and pointer members. Important coverage includes legal dereference/`sizeof`/`_Alignof` use, strict arity, direct-member-access requirement, side-effect bans, prohibition on assigning/passing/returning the pseudo-reference value, illegal arithmetic/subscript on it, fallback `void *` behavior for unannotated members, and return-type specialization based on counter field type. Integration role: defines a very constrained front-end-only API for safe counted-by metadata access; study note: expression-form restrictions are the main feature here.

## `sources/llvm-project/clang/test/Sema/builtin-counted-by-ref.cpp`
Purpose: C++ mode check that `counted_by` is ignored. The flexible array member in `fam_struct` produces a warning. Integration role: documents language-mode limitation for this C-centric feature.

## `sources/llvm-project/clang/test/Sema/builtin-cpu-supports.c`
Purpose: target-specific validation for `__builtin_cpu_supports`, `__builtin_cpu_is`, and `__builtin_cpu_init`. Important cases cover invalid literal names, non-literal args, x86 microarchitecture level strings, unsupported builtin usage on AArch64, loose warnings on RISC-V, and PowerPC CPU-name validation. Integration role: keeps CPU-query builtins aligned with per-target feature/name tables.

## `sources/llvm-project/clang/test/Sema/builtin-dump-struct.c`
Purpose: tests `__builtin_dump_struct` argument validation and callable-printer signature compatibility. `invalid_uses` covers arity, non-struct first args, non-callable second args, and bad printer prototypes; `valid_uses` shows accepted function pointers, blocks, struct/union pointers, and permissive callable signatures. Integration role: protects a debugging builtin whose second argument is invoked with generated format strings.

## `sources/llvm-project/clang/test/Sema/builtin-expect-with-probability-avr.cpp`
Purpose: AVR-mode validation for `__builtin_expect_with_probability`. It checks valid constants, out-of-range probabilities, non-constant expressions, wrong types, NaN/Inf rejection, and near-boundary floating-point cases. Integration role: same semantic contract as generic mode, but on a target lacking some other constexpr features this still must behave consistently.

## `sources/llvm-project/clang/test/Sema/builtin-expect-with-probability.cpp`
Purpose: general semantic/constexpr test for `__builtin_expect_with_probability`. Important coverage includes constant-folding in CFG and templates (`test_no_warn`, `tempf`, `constf`), template non-type argument use, accepted constexpr floats/ints, rejected runtime or invalid probabilities, and NaN/Inf handling. Integration role: ensures the builtin behaves as a pure constant-preserving wrapper around the first argument while validating the probability operand.

## `sources/llvm-project/clang/test/Sema/builtin-fpclassification.c`
Purpose: tests `__builtin_fpclassify` and `__builtin_isfinite` typing, plus AST shape under `-ast-dump`. `AST_CHECK` mode FileChecks implicit casts and builtin calls; normal mode checks bad classifier arg type and non-floating classification operand errors. Integration role: combines semantic validation with AST stability for floating-point classification builtins.

## `sources/llvm-project/clang/test/Sema/builtin-longjmp.c`
Purpose: verifies where `__builtin_longjmp` / `__builtin_setjmp` lower to LLVM SJLJ intrinsics and where they are rejected. `do_jump` and `do_setjmp` are compiled under multiple targets, with `FileCheck` expecting intrinsic calls on supported ones and `expected-error` on unsupported ones. Integration role: bridges Sema target support with IR lowering contracts.

## `sources/llvm-project/clang/test/Sema/builtin-loongarch-check-target-feature.cpp`
Purpose: checks that LoongArch LSX builtins require appropriate target features. Global initializers `foo` and `bar` use LSX/frecipe builtins without enabling features, expecting errors. Integration role: front-end target-feature gating for architecture builtins.

## `sources/llvm-project/clang/test/Sema/builtin-masked.c`
Purpose: semantic validation for generic masked load/store/gather/scatter builtins. Important coverage includes arity, boolean-mask requirements, vector-length agreement, passthrough vector typing, scalar-pointer requirements, qualifier/address-space/_Atomic mismatches, and const/volatile rejection where writes are implied. Integration role: protects strict polymorphic typing of vector masked-memory builtins.

## `sources/llvm-project/clang/test/Sema/builtin-masked.cpp`
Purpose: C++ template-instantiation companion for masked builtins. Template helpers `load` and `store` intentionally pass vector pointers where scalar pointers are required, and `test_masked` drives instantiation notes. Integration role: ensures diagnostics survive template substitution cleanly.

## `sources/llvm-project/clang/test/Sema/builtin-memcpy.c`
Purpose: regression test for `__builtin_memcpy` on zero-sized structs/arrays. Function `b` expects a size-warning instead of crashing; C++ adds a constexpr variant `b2` and notes GCC difference. Integration role: protects sanitizer/object-size diagnostics and constant-evaluator robustness on edge-size aggregates.

## `sources/llvm-project/clang/test/Sema/builtin-object-size.c`
Purpose: tests `__builtin_object_size` / `__builtin_dynamic_object_size` argument validation and downstream checked-builtin diagnostics. Important coverage includes mode range checks, overflow warnings for checked libc builtins, incomplete-type-containing flexible arrays (`pr28314`), statement-expression/address-of-array corner cases (`pr31843`), and flexible-array member sizing in `rd36094951_*`. Integration role: ties object-size reasoning to fortified builtin diagnostics; study note: the `DYNAMIC` macro flips the tested builtin but the semantic expectations are mostly shared.

## `sources/llvm-project/clang/test/Sema/builtin-pragma-intrinsic-namespace.cpp`
Purpose: MSVC `#pragma intrinsic` lookup test across namespace scopes and optional `extern "C"`. `_umul128` is declared once, pragmas are placed outside/inside/inside nested anonymous namespaces, and `foo` calls it. Integration role: ensures pragma intrinsic mapping is attached regardless of surrounding namespace nesting.

## `sources/llvm-project/clang/test/Sema/builtin-pragma-intrinsic.c`
Purpose: tests whether `#pragma intrinsic(_InterlockedOr64)` from a system header or local file makes the builtin declaration available before/after use on Windows ARM64. `foo` calls through a macro from `builtin-system-header.h`, and diagnostics differ by compile-time macro configuration. Integration role: covers interaction between pragma-driven intrinsic exposure and undeclared-library-function diagnostics.

## `sources/llvm-project/clang/test/Sema/builtin-prefetch.c`
Purpose: validates `__builtin_prefetch` arity and constant-range requirements. It checks optional argument counts, non-constant/non-integer locality/read-write args, and valid ranges `[0,1]` and `[0,3]`. Integration role: simple frontend contract test for a common optimization builtin.

## `sources/llvm-project/clang/test/Sema/builtin-preserve-access-index.c`
Purpose: generic builtin test for `__builtin_preserve_access_index` outside BPF-specific attribute contexts. Important cases include arity errors, qualifier-dropping return warnings, identity typing on pointers/scalars, member access on `struct s`, and use on statement expressions / arithmetic results. Integration role: confirms the builtin is type-transparent while preserving access-path metadata.

## `sources/llvm-project/clang/test/Sema/builtin-redecl.cpp`
Purpose: checks which builtins may be redeclared. Library builtins like `exit` are OK, but hard builtins `__builtin_va_copy` and `__builtin_va_end` are not; `__builtin_assume_aligned` is explicitly redeclared with the expected compatible type, and `__va_start` is declared too. Integration role: protects the boundary between builtin identifiers with overridable library linkage and fixed compiler intrinsics.

## `sources/llvm-project/clang/test/Sema/builtin-returnaddress.c`
Purpose: warning test for unsafe nonzero arguments to `__builtin_return_address` and `__builtin_frame_address`, including a C++ template instantiation case. Symbols `a`-`d`, `RA`, and `foo` cover direct and templated calls. Integration role: keeps the frame-address warning policy consistent without banning the builtin outright.

## `sources/llvm-project/clang/test/Sema/builtin-setjmp.c`
Purpose: redeclaration and builtin-attribute test for library `setjmp` / `_setjmp`. Compile-time modes vary whether `jmp_buf` and declarations exist; `use` and `use_mingw` then check implicit builtin recognition, mismatch warnings, and AST dump presence of `BuiltinAttr` and `ReturnsTwiceAttr`. Integration role: ensures libc redeclarations mesh with compiler builtin knowledge across C and C++.

## `sources/llvm-project/clang/test/Sema/builtin-spirv-amdgcn-atomic-inc-dec-failure.cpp`
Purpose: SPIR-V AMD host/device analogue of the AMDGCN atomic inc/dec host misuse test. `test_host` triggers host-side errors for device-only builtins. Integration role: confirms auxiliary triple handling preserves device-only builtin restrictions.

## `sources/llvm-project/clang/test/Sema/builtin-stackaddress.c`
Purpose: stricter argument-validation test for `__builtin_return_address`, `__builtin_frame_address`, and `__builtin_stack_address`. It checks constant-integer requirements, accepted range `[0,65535]`, and too-many-args for `__builtin_stack_address`. Integration role: complements the warning-only file by validating hard frontend argument constraints.

## `sources/llvm-project/clang/test/Sema/builtin-stdc-bit-functions.c`
Purpose: exhaustive C23 `<stdbit.h>` / `__builtin_stdc_*` conformance test. It covers all 14 unsigned-bit builtins over standard integer types, `_BitInt`, `__int128`, `unsigned long` width variability, truncation semantics, error cases for bool/enums/signed/floats, and typed wrapper macros from `<stdbit.h>` when available. Integration role: this is a major semantic contract for new C23 bit utilities; risk/study note: many assertions encode exact width-sensitive behavior and overflow-to-zero rules for `bit_ceil`.

## `sources/llvm-project/clang/test/Sema/builtin-stdc-rotate.c`
Purpose: C23 rotate builtin test for `__builtin_stdc_rotate_left/right` and typed `<stdbit.h>` wrappers. Important coverage includes standard types, `_BitInt`, very large positive/negative rotate counts, modulo-width normalization, width-1 types, arity errors, and first/second argument type constraints. Integration role: defines rotate semantics precisely, especially normalization of signed counts and width-based wrapping.

## `sources/llvm-project/clang/test/Sema/builtin-unary-fp.c`
Purpose: baseline unary floating-point builtin validation. It checks correct use of `__builtin_isfinite/isinf/isinf_sign/isnan/isnormal` and `__builtin_fpclassify`, plus wrong-type and wrong-arity diagnostics and an implicit-conversion warning among classifier result arguments. Integration role: compact smoke test for classic FP classification builtins.

## `sources/llvm-project/clang/test/Sema/builtin_objc_msgSend.c`
Purpose: no-diagnostics declaration sanity test around Objective-C runtime types and `objc_msgSend`. It defines minimal `Class`, `id`, and `SEL` types plus the external variadic function. Integration role: keeps Clang happy with canonical ObjC runtime declarations in plain semantic mode.

## `sources/llvm-project/clang/test/Sema/builtin_set_flt_rounds.c`
Purpose: target-gated test for `__builtin_set_flt_rounds`. On unsupported x86_64 it errors as unavailable; on MIPS the wrong-type struct argument is also checked. Integration role: distinguishes backend support from ordinary parameter typing.

## `sources/llvm-project/clang/test/Sema/builtin_vectorelements.c`
Purpose: validates `__builtin_vectorelements` only accepts vector types. It rejects scalars, pointers, ordinary typedefs, variables of non-vector type, and a struct, while accepting vector typedefs and vector expressions. Integration role: small type-trait builtin contract test.

## `sources/llvm-project/clang/test/Sema/builtins-aarch64.c`
Purpose: AArch64 `__clear_cache` builtin declaration/use test. It accepts `char *` and `void *` pointer arguments and rejects a zero-argument call, with optional prior declaration under `TEST1`. Integration role: ensures builtin and user declaration interop plus non-variadic arity on AArch64.

## `sources/llvm-project/clang/test/Sema/builtins-arm-exclusive-124.c`
Purpose: ARM M-profile exclusive-access builtin availability test where 1/2/4-byte exclusives exist but 8-byte `ldrexd/strexd` do not. Functions `test_ldrex`, `test_strex`, `test_ldrexd`, and `test_strexd` validate accepted pointer widths and architecture-level rejection of 8-byte forms. Integration role: front-end target-feature gating for ARM exclusive memory builtins.

## `sources/llvm-project/clang/test/Sema/builtins-arm-exclusive-4.c`
Purpose: Armv6 exclusive builtin test for architectures with only 4-byte exclusives. It accepts `int *` for `ldrex/strex`, rejects other widths, and rejects all `ldrexd/strexd`. Integration role: complements the previous ARM file with an older architecture capability matrix.
