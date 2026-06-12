# Research: sources/gcc/gcc/trans-mem.h

## Purpose
`trans-mem.h` is the small public interface for GCC's transactional-memory support. It exposes runtime property bit definitions that must match `libitm.h` and declares the helper/query functions implemented in `trans-mem.cc`.

## Important APIs/data structures
- Property bit macros:
  - `PR_INSTRUMENTEDCODE`, `PR_UNINSTRUMENTEDCODE`, `PR_MULTIWAYCODE`
  - `PR_HASNOXMMUPDATE`, `PR_HASNOABORT`, `PR_HASNOIRREVOCABLE`
  - `PR_DOESGOIRREVOCABLE`, `PR_HASNOSIMPLEREADS`
  - `PR_AWBARRIERSOMITTED`, `PR_RARBARRIERSOMITTED`
  - `PR_UNDOLOGCODE`, `PR_PREFERUNINSTRUMENTED`
  - `PR_EXCEPTIONBLOCK`, `PR_HASELSE`, `PR_READONLY`
- Exported functions:
  - `compute_transaction_bits`
  - `is_tm_ending`
  - `build_tm_abort_call`
  - `is_tm_safe`
  - `is_tm_pure`
  - `is_tm_may_cancel_outer`
  - `is_tm_ending_fndecl`
  - `record_tm_replacement`
  - `tm_malloc_replacement`

## Control flow
The header itself has no executable control flow. Its role is to define the contract that other GCC components use:
- consumers can classify calls or declarations with `is_tm_*` queries,
- front ends can synthesize TM abort calls with `build_tm_abort_call`,
- attribute- or runtime-driven replacement mappings can be registered through `record_tm_replacement`,
- pass orchestration code can compute transaction property bits via `compute_transaction_bits`.

## Dependencies
- Requires GCC core types such as `gimple`, `tree`, and `location_t` to be visible at inclusion sites.
- Bit definitions are explicitly coupled to `libitm.h`; the header comment states they must match the runtime enumerations.
- Implementation dependencies live in `trans-mem.cc`, not in this header.

## Integration points
- Front ends and middle-end TM passes include this header to share the same safety/purity/ending predicates.
- Replacement mapping APIs connect language attributes or builtins to TM-aware wrapper functions.
- The runtime property macros let GCC-generated metadata agree with `libitm`'s interpretation of transaction characteristics.

## Risks
- The bit macros are ABI-like: if they drift from `libitm.h`, compiled code and runtime may disagree on transaction properties.
- The header exposes behavior-critical predicates but not their policy details; callers depend on `trans-mem.cc` staying semantically stable.
- Because the interface uses raw `tree` and `gimple *`, misuse at call sites can compile but classify the wrong entity kind.

## Test/build signals
- The `#ifndef GCC_TRANS_MEM_H` guard is conventional and minimal.
- The strongest build signal is the comment that the `PR_*` constants must match `libitm.h`; integration tests or runtime failures would surface mismatches.
- Successful compilation of any TM-enabled GCC component depends on these declarations remaining synchronized with `trans-mem.cc`.
