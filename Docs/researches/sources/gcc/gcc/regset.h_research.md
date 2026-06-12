# Research: sources/gcc/gcc/regset.h

## Purpose
`regset.h` defines GCC's register-set abstraction as a thin wrapper over the generic bitmap implementation. It provides naming, allocation, mutation, and iteration macros tailored for sets of register numbers, plus conversion support between bitmap-backed regsets and `HARD_REG_SET`.

## Important APIs/data structures
- Type aliases:
  - `typedef bitmap_head regset_head`
  - `typedef bitmap regset`
- Allocation and lifetime:
  - `ALLOC_REG_SET(OBSTACK)`
  - `FREE_REG_SET(REGSET)`
  - `INIT_REG_SET(HEAD)`
  - `CLEAR_REG_SET(HEAD)`
- Set algebra and predicates:
  - `REG_SET_EMPTY_P`
  - `COPY_REG_SET`
  - `REG_SET_EQUAL_P`
  - `AND_REG_SET`
  - `AND_COMPL_REG_SET`
  - `IOR_REG_SET`
  - `IOR_REG_SET_HRS`
  - `XOR_REG_SET`
  - `IOR_AND_COMPL_REG_SET`
- Single-register operations:
  - `CLEAR_REGNO_REG_SET`
  - `SET_REGNO_REG_SET`
  - `REGNO_REG_SET_P`
- Conversion and iteration:
  - `reg_set_to_hard_reg_set(HARD_REG_SET *, const_bitmap)`
  - `REG_SET_TO_HARD_REG_SET(TO, FROM)` macro wrapper that clears `TO` first
  - `reg_set_iterator`
  - `EXECUTE_IF_SET_IN_REG_SET`
  - `EXECUTE_IF_AND_COMPL_IN_REG_SET`
  - `EXECUTE_IF_AND_IN_REG_SET`
- Shared storage and debugging:
  - `extern bitmap_obstack reg_obstack`
  - `extern void dump_regset(regset, FILE *)`

## Control flow
- The header has no standalone execution path; it standardizes how clients should manipulate register sets:
  - initialize or allocate the bitmap-backed set;
  - perform bitmap-style boolean operations through regset-specific names;
  - iterate registers with bitmap iterators;
  - convert to `HARD_REG_SET` when interacting with hard-register-specific code.
- `REG_SET_TO_HARD_REG_SET` encodes one important sequencing rule directly: it clears the target hard-reg set before populating it from the bitmap view.

## Dependencies
- Completely depends on GCC's bitmap infrastructure for storage, allocation, and iteration semantics.
- Depends on `HARD_REG_SET` and `bitmap_view<HARD_REG_SET>` for mixed regset/hard-reg operations.
- Uses the global `reg_obstack` allocator, which couples regset lifetime to the register-analysis allocation domain.
- The dump helper is implemented in `df-core.cc`, which the header notes is an inconsistent consumer of bitmap vs. regset types.

## Integration points
- Used by dataflow, register allocation, and optimization code whenever a pass needs a sparse set of register numbers but wants register-oriented naming rather than raw bitmap APIs.
- `regrename.cc` indirectly benefits from this abstraction when converting DF live bitmaps to `HARD_REG_SET` using `REG_SET_TO_HARD_REG_SET`.
- Bridges generic dataflow bitmaps with hard-register logic, especially in code that must move between pseudo-reg-number sets and hard-register masks.
- The explicit TODO comment documents an integration debt: GCC mixes `bitmap` and `regset` inconsistently, especially around IRA and DF code.

## Risks
- `regset` is only a typedef over `bitmap`, so type distinctions are documentary rather than enforced. Mixing raw bitmap and regset APIs is easy and already called out as a project-wide cleanup issue.
- Allocation domain matters: clients that assume heap ownership instead of obstack ownership can leak or free incorrectly.
- `REG_SET_TO_HARD_REG_SET` silently truncates the conceptual universe from arbitrary register numbers to hard registers; misuse can hide pseudo-register assumptions.
- Because this is macro-heavy, incorrect argument types or repeated-expression side effects will be caught late or not at all.

## Test/build signals
- Build signal is mostly compile-time compatibility with bitmap APIs and `HARD_REG_SET` conversion helpers.
- Runtime signal comes from all passes that manipulate live, kill, or allocation sets; failures usually manifest as incorrect liveness or allocation decisions rather than isolated crashes.
- The header's TODO is itself a maintenance signal: any cleanup that strengthens type distinctions here will have broad downstream effects.
