# Research: sources/gcc/gcc/shrink-wrap.h

## Purpose
This header declares the public entry points for GCC's RTL shrink-wrapping optimization and exposes the feature gate used by backend passes.

## Important APIs/data structures
- `requires_stack_frame_p(rtx_insn *, HARD_REG_SET, HARD_REG_SET)`: legality query for whether an instruction needs frame/prologue setup.
- `try_shrink_wrapping(edge *entry_edge, rtx_insn *prologue_seq)`: classic shrink-wrap transformation.
- `try_shrink_wrapping_separate(basic_block first_bb)`: component-wise shrink-wrap pass.
- `use_shrink_wrapping_separate(void)`: predicate for whether separate shrink wrapping is usable in the current function.
- `SHRINK_WRAPPING_ENABLED`: macro combining `flag_shrink_wrap` with `targetm.have_simple_return()`.

## Control flow
- The header itself is declarative; callers query the feature macro/predicate and invoke one of the transformation entry points during backend pipeline execution.
- The classic and separate modes are intentionally split, letting callers or later code test whether fine-grained handling was enabled.

## Dependencies
- Includes `function.h` for CFG/basic-block and function types.
- Assumes RTL types like `rtx_insn` and hard-register-set definitions are visible to includers.
- Depends indirectly on global option flags and target hooks referenced by the macro and implementations.

## Integration points
- Consumed by RTL backend code that schedules or coordinates prologue/epilogue placement.
- Provides the contract between generic backend orchestration and the implementation in `shrink-wrap.cc`.

## Risks
- The public macro can suggest the optimization is available even when function-specific conditions later cause the implementation to bail out, so callers must not over-assume success.
- As a narrow interface, any signature or semantic change ripples into backend pass scheduling code.

## Test/build signals
- Presence of `flag_shrink_wrap` and target hook checks identifies this as backend optimization control surface rather than generic utility code.
- Actual behavioral testing is expected through RTL/backend regression tests rather than standalone unit tests in this header.
