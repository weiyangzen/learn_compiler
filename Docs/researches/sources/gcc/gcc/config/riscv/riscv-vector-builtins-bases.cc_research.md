# Research: sources/gcc/gcc/config/riscv/riscv-vector-builtins-bases.cc

## Purpose
This file is the implementation body for RISC-V RVV builtin semantics at the `function_base` layer. It converts declarative builtin families into concrete behavior for GCC by defining one class per intrinsic family or special case, then publishing singleton instances through `namespace bases`. The core responsibilities are instruction expansion to RTL, selected GIMPLE folding for tuple helpers, call property metadata, and policy decisions such as whether VL, tail policy, mask policy, or overloads apply.

## Important APIs and Data Structures
- `enum lst_type` classifies load/store families as unit-stride, strided, or indexed and feeds templated implementations.
- `template<bool VLMAX_P> class vsetvl` implements `vsetvl` and `vsetvlmax` expansion, including XTheadVector-specific operand formation and normalized SEW/LMUL handling for standard RVV.
- `template<bool STORE_P, lst_type LST_TYPE, bool ORDERED_P> class loadstore` is the shared engine for scalar, strided, and indexed memory builtins. It selects exact instruction codes based on load/store role, ordering, and EEW relationships.
- The file defines many specialized `function_base` subclasses such as `binop`, `unop`, `widen_binop`, `icmp`, `vmerge`, `vset`, `vget`, `vcreate`, `read_vl`, segment load/store helpers, vendor-width helpers, and crypto helpers.
- Common GCC helper types and APIs are used throughout: `function_expander`, `function_instance`, `gimple_folder`, `function_checker`, `rtx`, `tree`, `machine_mode`, `emit_move_insn`, `expand_normal`, and many `code_for_*` selectors from generated instruction tables.
- The `BASE(NAME)` macro at the end exports singleton objects as `bases::NAME`, which is the registry consumed elsewhere.

## Control Flow
- The dominant control flow is virtual dispatch from the RVV builtin framework into per-builtin `function_base` methods.
- Most classes override `expand` to select or synthesize RTL. Simple families forward directly to `e.use_exact_insn(...)`; more complex cases branch on operand mode, EEW ratios, ordered vs unordered access, or target feature flags.
- Some classes override policy methods such as `apply_vl_p`, `apply_tail_policy_p`, `apply_mask_policy_p`, and `can_be_overloaded_p` so the naming/build layer can construct the right APIs and call lowering can attach the right operands.
- A smaller subset overrides `fold` for tuple helpers:
  - `vset` rewrites a tuple update into a tuple copy plus element store.
  - `vget` rewrites into a tuple element extraction.
  - `vcreate` rewrites into a clobber plus per-element stores.
- Classes such as `vset` and `vget` also provide RTL expansion paths using `simplify_gen_subreg` and tuple-mode offsets when folding does not apply.
- The file ends with static singleton definitions and `BASE(...)` exports, completing registration after all class bodies are defined.

## Dependencies
- Includes broad GCC internals: `tree.h`, `rtl.h`, `gimple*.h`, `emit-rtl.h`, `optabs.h`, `recog.h`, `explow.h`, and generated `insn-codes.h`.
- Depends directly on `riscv-vector-builtins.h` for shared RVV metadata such as `builtin_types`, suffix/type tables, tuple helpers, predication types, and expander/checker abstractions.
- Includes `riscv-vector-builtins-shapes.h` and `riscv-vector-builtins-bases.h` to align implementation with the public shape/base registries.
- Relies on target hooks and constants such as `TARGET_XTHEADVECTOR`, `BYTES_PER_RISCV_VECTOR`, `UNSPEC_*`, FRM/VXRM ranges, and RVV mode helpers like `get_vlmul`, `get_nf`, `riscv_vla_mode_p`, and `riscv_tuple_mode_p`.

## Integration Points
- `riscv-vector-builtins-functions.def` names base objects indirectly through `NAME`, and the builder layer resolves those names to `bases::NAME` pointers exported here.
- `riscv-vector-builtins-shapes.cc` combines these `function_base` instances with shape objects, operand descriptors, and predication schemes to create public builtin declarations.
- GCC expansion and fold pipelines call into these classes during intrinsic lowering, so this file sits between front-end builtin declaration generation and backend RTL instruction emission.
- The later crypto, tuple, segment, and vendor-specific builtin sections show that the file is not limited to core RVV arithmetic; it is the central semantic registry for multiple RVV-related extension families.

## Risks
- The file is large and heavily pattern-driven, so sync drift between declarative entries, singleton exports, and actual class semantics is a maintenance risk.
- Many expansion paths assume exact mode relationships and use `gcc_unreachable()` on unsupported ratios. New modes or malformed metadata could turn modeling gaps into ICEs.
- XTheadVector-specific branches and tuple-mode-only folds create target-dependent behavior that is easy to regress if the surrounding type metadata changes.
- Overload eligibility, tail/mask policy handling, and FRM/VXRM immediate validation are spread across many classes; inconsistent overrides can silently produce wrong APIs or wrong lowering.
- Because singleton objects are exported by name, naming or registration mistakes produce link-time or missing-builtin failures rather than localized compile errors.

## Test/Build Signals
- Build correctness is signaled primarily by successful compilation against generated instruction-code tables and by successful linkage of every `bases::` symbol declared in the header.
- The presence of `fold`, `check`, and `expand` overrides indicates this file participates in parsing, semantic checking, GIMPLE folding, and RTL expansion, so regressions can surface in multiple compiler phases.
- There are no tests in this file. Expected validation comes from GCC RISC-V RVV intrinsic tests, target-enabled bootstrap/build coverage, and compile-only checks that exercise overload naming plus backend lowering.
- No build or test commands were run during this research task.
