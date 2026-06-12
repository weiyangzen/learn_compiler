# Research: sources/gcc/gcc/config/moxie/moxie-protos.h

## Purpose

`moxie-protos.h` is the small public declaration header for backend helpers implemented in `moxie.cc` and referenced from the Moxie machine description or target macros. It keeps the implementation file decoupled from callers that only need selected entry points.

## Important APIs and Data Structures

The header publishes four functions:

- `moxie_expand_prologue`
- `moxie_expand_epilogue`
- `moxie_initial_elimination_offset`
- `moxie_offset_address_p`

These cover:

- frame construction and teardown
- elimination of virtual frame/argument pointers
- recognition of offsettable memory addresses in the narrow Moxie addressing model

There are no data structures in this header; it is a pure prototype surface.

## Control Flow

This header participates in control flow indirectly:

1. Machine-description patterns call `moxie_expand_prologue` and `moxie_expand_epilogue` during function entry/exit expansion.
2. Frame elimination macros use `moxie_initial_elimination_offset`.
3. Address predicates or output patterns can use `moxie_offset_address_p` to distinguish offsettable memory operands.

## Dependencies

- Depends on GCC RTL types like `rtx`.
- Depends on `moxie.cc` to define the declared functions.
- Couples to the Moxie machine description and target macros, which are not in this file set but are the natural consumers.

## Integration Points

- Serves as the narrow bridge from `moxie.cc` into generated/backend-facing code.
- Keeps only the backend entry points visible; most helper logic in `moxie.cc` remains private and hook-driven.

## Risks

- Because the header is so small, its main risk is declaration drift: if `moxie.cc` changes function signatures, dependent generated code will fail or miscompile.
- The published surface focuses on frame and address handling, which are also the most target-specific and correctness-sensitive parts of the simple Moxie backend.

## Test/Build Signals

- Build success is the primary signal: these declarations must match generated references from the machine description.
- Runtime validation should include prologue/epilogue and frame-elimination tests, since three of the four declarations feed that path directly.
- Addressing tests covering displacement-based memory operands provide the best signal for `moxie_offset_address_p`.
