# Research: sources/cargo/crates/rustfix/proptest-regressions/replace.txt

## Purpose
Stores persisted regression seeds for property-based tests covering the replacement engine. It ensures historically failing randomized inputs are replayed before novel proptest cases are generated.

## Important APIs/Data Structures
The file is a proptest regression corpus in the standard text format. The relevant data are the encoded RNG seeds and the shrunk counterexamples, such as the empty-string roundtrip and empty replacement-range cases.

## Control Flow
There is no direct runtime logic here; proptest reads this file automatically during `replace.rs` test execution. Each listed seed reruns a previously problematic case and verifies it still passes.

## Dependencies
Consumed by the `proptest` crate and tied specifically to the `replace` module tests. It has no standalone meaning outside that test harness.

## Integration Points
Acts as durable memory between randomized test runs and version control. It links the generated property tests in `replace.rs` with concrete reproductions of past failures.

## Risks
Regression files can go stale if test semantics or generator shapes change, making seeds harder to interpret. Because the contents are opaque seeds rather than descriptive tests, maintainers need the surrounding property test to understand what behavior is being protected.

## Test/Build Signals
This file is itself a test signal: its presence indicates the replacement engine has seen real fuzz regressions before. The documented shrunk cases show that empty input and zero-length replacements were important edge conditions.
