# Research: sources/gcc/gcc/sanitizer.def

## Purpose
This definition file is the canonical builtin inventory for GCC sanitizer support. It enumerates the builtins used by AddressSanitizer, HWAddressSanitizer, ThreadSanitizer, UBSan, and sanitizer coverage, and documents that front ends or `asan.cc` materialize them through macro expansion.

## Important APIs/data structures
- `DEF_BUILTIN_STUB(BEGIN_SANITIZER_BUILTINS, ...)` and `DEF_BUILTIN_STUB(END_SANITIZER_BUILTINS, ...)` bracket the sanitizer builtin range.
- `DEF_SANITIZER_BUILTIN(ENUM, NAME, TYPE, ATTRS)` entries define builtin enum values, runtime symbol names, builtin function type descriptors, and attribute lists.
- Major builtin families in this file:
  - ASan load/store/report/init and stack/global poisoning helpers
  - HWASan load/store/tag helpers
  - TSan memory, function, vptr, volatile, and atomic helpers
  - UBSan handler entry points, including aborting variants
  - Sanitizer coverage hooks such as `__sanitizer_cov_trace_pc`, `trace_cmp*`, `trace_const_cmp*`, `trace_cmpf`, `trace_cmpd`, and `trace_switch`

## Control flow
There is no runtime control flow here. The file's control structure is macro-driven:
- a consumer defines `DEF_BUILTIN_STUB` and `DEF_SANITIZER_BUILTIN`,
- includes this file,
- and receives generated builtin declarations or tables in the consumer's chosen form.
The ordering itself is meaningful; the ASan report/check builtins explicitly carry a warning comment that some GCC code relies on their relative order.

## Dependencies
- This file assumes inclusion from a context that defines `DEF_BUILTIN_STUB` and `DEF_SANITIZER_BUILTIN`.
- It also depends on builtin type macros such as `BT_FN_VOID_UINT64_UINT64` and attribute-list macros such as `ATTR_NOTHROW_LEAF_LIST`, supplied by the including builtin-definition machinery.

## Integration points
- `sancov.cc` uses the sanitizer coverage builtin enum names defined here.
- `sanopt.cc` expands or reasons about internal sanitizer checks that eventually map onto builtin/runtime entry points represented in this file.
- The comment states that C-family frontends create these builtins in `c-family/c-common.cc`, while other frontends use `asan.cc`.

## Risks
- Because consumers depend on enum names and some rely on declaration order, edits are high-risk even when they look mechanical.
- The file mixes multiple sanitizer families in one registry, so an incorrect type or attribute can break unrelated frontends or middle-end passes.
- As a macro data source, mistakes may surface far from the actual defect site during generated builtin creation or later lowering.

## Test/build signals
- Successful GCC builds require all consumers of this file to agree on the macro contract.
- The explicit sanitizer-coverage block near the end is a direct build signal for `sancov.cc`, which references `BUILT_IN_SANITIZER_COV_*` identifiers defined here.
- The file contains no direct tests; validation is indirect through builtin generation, pass compilation, and runtime sanitizer instrumentation paths.
