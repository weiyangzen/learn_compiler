# Chunk Research: chunk_b0382a23691a_0005

Source path: `sources/gcc/gcc/config/aarch64/aarch64.cc`
Line range: 33422-34299

## Scope

This chunk covers the tail of the AArch64 target-specific selftest block and the complete final target hook binding table for `aarch64.cc`. The slice starts in the middle of `selftest::aarch64_test_fractional_cost`, defines two additional selftests, registers all AArch64 selftests through `TARGET_RUN_TARGET_SELFTESTS` under `CHECKING_P`, maps many GCC target hooks to AArch64 implementations or generic hooks, instantiates `struct gcc_target targetm = TARGET_INITIALIZER`, and includes the generated GC metadata header `gt-aarch64.h`.

The chunk is mostly integration code rather than algorithm implementation: it connects functions and constants defined elsewhere in this file or GCC core headers to GCC's `targetm` hook structure.

## APIs And Hook Bindings

- `selftest::aarch64_test_fractional_cost()` is already open when the chunk begins. Visible assertions validate `fractional_cost` comparison operators against other `fractional_cost` values and integer literals, plus `ceil()` saturation behavior near `uint32_t` limits and `as_double()`.
- `selftest::aarch64_test_sysreg_encoding_clashes()` builds a `hash_map<nofree_string_hash, std::vector<const sysreg_t*>>` from `aarch64_sysregs` encodings and asserts that duplicate encodings differ by either `properties` or `arch_reqs`.
- `selftest::aarch64_test_sve_folding()` enables SVE with `aarch64_target_switcher`, validates tree folding for polynomial `BIT_NOT_EXPR`, then checks RTL simplification and lowpart extraction for predicate-vector `AND`, `IOR`, and `XOR` operations involving `VNx16BImode` constants and smaller predicate modes.
- `extern void aarch64_json_tunings_tests();` declares an external selftest provider, presumably generated or implemented in another tuning-related translation unit.
- `selftest::aarch64_run_selftests()` is the AArch64 selftest dispatcher. It calls `aarch64_test_loading_full_dump`, the visible `fractional_cost`, sysreg clash, and SVE folding tests, then `aarch64_json_tunings_tests`.
- `TARGET_RUN_TARGET_SELFTESTS` is defined as `selftest::aarch64_run_selftests` only when `CHECKING_P` is enabled.
- `struct gcc_target targetm = TARGET_INITIALIZER;` materializes the target hook table after all `TARGET_*` macro overrides in this file are in place.

The hook macro table binds AArch64 functions into broad GCC subsystems:

- Assembly output and object-format hooks: file start/end, MI thunks, trampolines, aligned data directives, PECOFF unaligned directives, patchable entries, CFI output, operand/address printing, address constants, and function epilogue thunk emission.
- ABI and calling convention hooks: varargs and VA-list construction, argument classification and advancement, raw argument/result modes, sibling-call eligibility, return value layout, structure returns, strict argument naming, callee ABI, custom function descriptors, shadow call stack availability, and multilib ABI naming.
- Type, language, and built-in hooks: builtin declarations/expansion/folding, C mode suffix handling, excess precision, `_BitInt` type info, floating type modes, mangling, invalid conversion/operator diagnostics, type-context verification, component type and declaration attribute merging, function type ABI, and SIMD clone hooks.
- Register allocation, reload, prologue/epilogue, and scheduling hooks: frame pointer and elimination decisions, conditional register usage, class sizing, reload class and secondary reloads, register/memory move costs, shrink wrapping, trampoline init, hard-register mode predicates, pressure classes, early rematerialization modes, extra live-on-entry state, late prologue/epilogue use, scheduler dispatch/issue/speculation/fusion hooks, and doloop eligibility.
- Vectorization and mode hooks: supported vector and array modes, vector misalignment, vector costs, preferred SIMD modes, autovectorization modes, vector type compatibility, vector alignment/reachability, permutation support, related vector modes, mask modes, conditional/empty-mask costs, preferred else values, and division lowering preference.
- Target option and function multiversioning hooks: option override/restore/print/attribute validation, version-attribute validation, current-function target setup, target clone validation, version priority comparison, cross-version resolvability, dispatcher generation, dispatcher lookup, and assembler-name mangling.
- Sanitizer, memory tagging, stack clash, and security hooks: ASan shadow offset, stack protector guard, stack clash alloca probe range, speculation-safe values, memory-tag address/tag operations, function descriptors, SLS BLR thunks, and shadow call stack support.

## Control Flow

- Selftests execute only in checking builds. `TARGET_RUN_TARGET_SELFTESTS` points GCC's selftest harness at `selftest::aarch64_run_selftests`, which runs each local test in fixed sequence.
- The visible tail of `aarch64_test_fractional_cost` is straight-line assertion code with no loops. It exercises relational operators, integer interoperability, `ceil()`, saturation behavior, and conversion to `double`.
- `aarch64_test_sysreg_encoding_clashes` has two phases: first it iterates over `aarch64_sysregs` and groups entries by `reg->encoding`; then it iterates over every duplicate group and checks every pair in that group. The nested pairwise loop enforces that duplicate encodings are not identical in both properties and architecture requirements.
- `aarch64_test_sve_folding` uses RAII-style target switching to make SVE available for the duration of the test. It creates two `VNx16BImode` predicate constants with a lambda, then loops over `VNx8BImode`, `VNx4BImode`, and `VNx2BImode`, building a pseudo register, lowpart subregs, and simplified boolean operations. Each operation is immediately checked by extracting the lowpart result back to the smaller mode.
- After the selftest block closes, control flow is preprocessor-driven. A long sequence of `#undef TARGET_*` and `#define TARGET_* ...` overrides hook defaults before `TARGET_INITIALIZER` expands into the final `targetm` initializer.
- Conditional hook registration depends on target/build macros: `TARGET_PECOFF`, `TARGET_AARCH64_MS_ABI`, `TARGET_BIG_ENDIAN_DEFAULT`, and `CHECKING_P`.

## State And Invariants

- `aarch64_test_sysreg_encoding_clashes` treats `aarch64_sysregs` as a stable table whose `encoding` string is the hash key. For repeated encodings to be valid, the entries must differ by `properties` or by `arch_reqs`; exact duplicates under the same encoding are rejected.
- The sysreg duplicate map stores pointers into the static `aarch64_sysregs` array and does not own the pointed-to data. The `hash_map` key type is `nofree_string_hash`, matching non-owned string storage.
- `aarch64_test_sve_folding` temporarily mutates target feature state through `aarch64_target_switcher`. Correct restoration is delegated to that switcher outside this chunk.
- Predicate-vector simplification invariants are explicit: masks with active low lanes preserve, zero, set to all-ones, or invert smaller predicate lowparts depending on operation and constant pattern.
- The hook table's invariant is ordering-sensitive: all macro overrides must occur before `TARGET_INITIALIZER`. Later overrides would not affect the already-instantiated `targetm`.
- Several hooks are constant policies rather than function pointers: anonymous bitfields affect alignment, C++ guard masks use only the low bit, narrow volatile bitfields are disabled, `TARGET_FLAGS_REGNUM` is `CC_REGNUM`, `TARGET_CALL_FUSAGE_CONTAINS_NON_CALLEE_CLOBBERS` and `TARGET_HAVE_SHADOW_CALL_STACK` are true, struct return registers are omitted, target documentation name is `"AArch64"`, section-anchor limits are `-256` and `4095`, custom function descriptor tag is `4`, and the constant anchor is `0x1000000`.

## Dependencies

- Selftest dependencies include GCC selftest assertion macros, RTL and tree folding APIs, `fractional_cost`, `aarch64_target_switcher`, SVE feature flag `AARCH64_FL_SVE`, `poly_int64`, scalar and vector machine modes, `rtx_vector_builder`, `lowpart_subreg`, RTL simplifiers, and global RTL constants such as `const0_rtx`, `const1_rtx`, `CONST0_RTX`, and `CONSTM1_RTX`.
- Sysreg clash testing depends on `aarch64_sysregs`, `sysreg_t`, `ARRAY_SIZE`, `hash_map`, `nofree_string_hash`, and `std::vector`. The comment states that the table is imported from `aarch64-sys-reg.def`.
- The final hook table depends on GCC target hook macro definitions and `TARGET_INITIALIZER`, normally provided by target/core headers included earlier in the file.
- Nearly every AArch64 hook target named here is implemented elsewhere in `aarch64.cc` or related AArch64 source files. This chunk binds them but generally does not define their behavior.
- `gt-aarch64.h` is generated by GCC's gengtype machinery and must be included after declarations needing GC metadata.
- Conditional MS ABI hooks depend on `TARGET_AARCH64_MS_ABI`; non-MS vararg lowering is only bound when that macro is `0`.

## Risks

- Chunk-boundary risk: line 33422 begins mid-function, so the setup for `aarch64_test_fractional_cost` and earlier arithmetic assertions are outside this chunk. The selftest dispatcher also calls `aarch64_test_loading_full_dump`, whose implementation is outside the requested range.
- Pairwise sysreg checking is quadratic in the number of entries sharing an encoding. The table is expected to keep duplicate groups small; large accidental duplicate groups would slow checking builds.
- The sysreg test allows duplicate encodings if either `properties` or `arch_reqs` differ. If two entries differ in irrelevant flags but remain semantically ambiguous to later lookup code, this test would not catch that ambiguity.
- SVE folding checks rely on exact RTL canonicalization by `simplify_gen_binary` and `lowpart_subreg`. A legitimate canonical-form change elsewhere could break the selftest even if generated code remains equivalent.
- Hook wiring is fragile because mistakes are compile-time valid when signatures match but behaviorally broad. A wrong hook binding can affect ABI, code generation, optimization, diagnostics, sanitizers, or debug info across the whole AArch64 backend.
- Duplicate macro definitions are visible for `TARGET_INVALID_UNARY_OP`; this is harmless because both definitions bind to `aarch64_invalid_unary_op`, but it is a maintenance smell and could hide future accidental divergence.
- Conditional hook sets must stay aligned with platform ABI macros. In particular, VA-list and varargs hooks differ between MS ABI and non-MS ABI builds.
- Constants such as section-anchor bounds, function descriptor bit, shadow call stack availability, and `TARGET_CONST_ANCHOR` encode ABI or code-generation assumptions that are not justified locally in this chunk.

## Unresolved Cross-Chunk References

- `aarch64_test_fractional_cost` begins at line 33395; its setup and first arithmetic assertions are in the previous chunk.
- `aarch64_test_loading_full_dump`, called by `aarch64_run_selftests`, is defined before this chunk.
- `fractional_cost` itself, including operator semantics, saturation rules, and `ceil()`/`as_double()` implementations, is defined outside this chunk.
- `aarch64_sysregs`, `sysreg_t`, and the source data in `aarch64-sys-reg.def` are outside this chunk and are needed to judge the sysreg duplicate policy.
- `aarch64_target_switcher`, SVE mode definitions, and the RTL/tree simplification implementations used by `aarch64_test_sve_folding` are outside this chunk.
- `aarch64_json_tunings_tests` is only declared here; its definition and generated tuning data are elsewhere.
- All functions referenced by `TARGET_*` hook macros, from `aarch64_stack_protect_guard` through `aarch64_mangle_decl_assembler_name`, are cross-chunk dependencies unless they were defined in earlier portions of `aarch64.cc` or other AArch64 files.
- The concrete layout of `struct gcc_target`, the default hook values, and the expansion of `TARGET_INITIALIZER` are defined in GCC core headers outside this chunk.
- The generated `gt-aarch64.h` include is outside the source file text and depends on build-time generation.
