# Research: sources/gcc/gcc/backend.h

## Purpose
`backend.h` is an aggregation header for common GCC backend requirements. Its role is to provide a stable include point for core backend compilation units that need the fundamental target-independent function, bitmap, and CFG/basic-block definitions.

## Important APIs/Data Structures
- The header intentionally defines no new APIs or types of its own.
- It aggregates these dependencies:
  - `tm.h`
  - `function.h`
  - `bitmap.h`
  - `sbitmap.h`
  - `basic-block.h`
  - `cfg.h`
- The file-level comment explicitly states the design rule: it "should contain only other include files."

## Control Flow
1. A backend source file includes `backend.h`.
2. The preprocessor pulls in the target-machine configuration (`tm.h`) plus core backend IR/function and CFG headers.
3. Downstream code relies on the aggregated types/macros from those included headers rather than anything defined locally in `backend.h`.

## Dependencies
- Entirely dependent on the included headers listed above.
- In practice, this means it transitively exposes function descriptors, bitmap utilities, basic block definitions, and CFG support to consumers.

## Integration Points
- Used as a convenience and consistency layer across backend source files such as `auto-profile.cc` and `avoid-store-forwarding.cc`.
- Helps enforce a shared baseline include set for backend code, reducing per-file include drift.
- Because it pulls in `basic-block.h` and `cfg.h`, it is a common bridge from generic backend code into CFG-aware analyses and transforms.

## Risks
- As an aggregation header, it can easily accumulate unnecessary transitive dependencies over time. That increases compile coupling and can mask the true dependency surface of consumers.
- The "include only" design relies on discipline. Adding declarations or logic here would turn a low-risk aggregator into a behavior-bearing header used widely across the backend.
- Changes in any transitive header can have broad rebuild impact because many backend files likely include `backend.h`.

## Test/Build Signals
- The strongest build signal is that it compiles cleanly as an include aggregator across many backend users.
- The self-imposed invariant in the comment is a maintenance/build signal: reviewers should treat non-include additions as a design regression.
- No standalone runtime tests or pass registrations are defined here.
