# Research: sources/gcc/gcc/function-abi.h

## Purpose

This header defines GCC's core abstraction for function ABIs as register-clobber contracts. It models both target-defined ABI families and function-specific ABI refinements, exposes helpers for accumulating ABI effects over regions of code, and publishes the global ABI descriptors used throughout the compiler.

## Important APIs/Data Structures

- `const size_t NUM_ABI_IDS = 12;` fixes the maximum number of simultaneously modeled ABI identifiers and enables ABI bitmasking.
- `class predefined_function_abi`
  - stores a target ABI ID, initialization bit, and three clobber views:
    - `m_full_reg_clobbers`
    - `m_full_and_partial_reg_clobbers`
    - `m_mode_clobbers[NUM_MACHINE_MODES]`
  - exposes predicates like `clobbers_full_reg_p`, `clobbers_at_least_part_of_reg_p`, and `clobbers_reg_p`
  - exposes set-valued accessors plus mutators `initialize` and `add_full_reg_clobber`
- `class function_abi`
  - wraps a `predefined_function_abi` plus a mask to describe either a plain ABI or a function-specific restricted ABI
  - mirrors the predefined clobber queries after intersecting with `m_mask`
  - implements equality/inequality on base ABI plus mask
- `class function_abi_aggregator`
  - stores `m_abi_clobbers[NUM_ABI_IDS]`
  - records callee ABIs with `note_callee_abi`
  - computes `caller_save_regs`
- `struct target_function_abi_info` owns `x_function_abis[NUM_ABI_IDS]`
- Macros `function_abis`, `default_function_abi`, and `eh_edge_abi` provide canonical access to global ABI descriptors.
- Free APIs:
  - `call_clobbers_in_region`
  - `call_clobbered_in_region_p`
  - `fntype_abi`
  - `fndecl_abi`
  - `insn_callee_abi`
  - `expr_callee_abi`

## Control Flow

Most logic in the header is inline selection and masking logic rather than complex flow:

1. A target initializes `predefined_function_abi` instances inside `x_function_abis`.
2. Clients obtain a `function_abi` from a type, decl, insn, or expression.
3. Query methods intersect the underlying ABI’s clobber sets with the function-specific mask when applicable.
4. Region walkers can accumulate callees through `function_abi_aggregator` and then ask which registers a caller must save.
5. Region queries can approximate mode-specific clobbers using ABI bitmasks plus observed masks through `call_clobbers_in_region` or `call_clobbered_in_region_p`.

## Dependencies

- GCC hard-register abstractions: `HARD_REG_SET`, `const_hard_reg_set`, hard-reg bit helpers, and `overlaps_hard_reg_set_p`.
- `machine_mode` and `NUM_MACHINE_MODES`.
- Switchable-target configuration via `SWITCHABLE_TARGET`.
- Tree and RTL forward declarations/types for the ABI query functions.

## Integration Points

- Shared contract between target backends and middle-end/backend passes that reason about call-preserved registers.
- Supports exception-edge modeling through `eh_edge_abi`, currently aliased to the default ABI.
- Serves as the public interface consumed by register allocation, call analysis, and interprocedural register-use refinement.
- Enables targets with multiple interoperable ABIs in a single translation unit by standardizing on numeric ABI IDs and fixed-size storage.

## Risks

- `NUM_ABI_IDS` is a hard cap; targets needing more ABI variants would require interface expansion.
- The header exposes macros for global ABI access, which are convenient but can hide target-state indirection and complicate debugging.
- `function_abi` relies on mask intersection for refinement; incorrect masks can under-approximate clobbers if upstream producers are wrong.
- Because the semantics distinguish full clobbers, partial clobbers, and mode-specific clobbers, consumers that use the wrong accessor can make overly optimistic liveness or availability assumptions.

## Test/Build Signals

- Build success requires consistent definitions of hard-register and mode primitives from the surrounding GCC backend headers.
- The inline helpers are exercised indirectly wherever GCC reasons about calls and register preservation.
- The declarations here are implemented by `function-abi.cc`; interface mismatches would show up as compile or link failures in the compiler build.
