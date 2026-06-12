# Research: sources/gcc/gcc/testsuite/jit.dg/test-validly-unreachable-block.c
## Purpose
Regression test for PR jit/66546, ensuring validation can be configured to accept unreachable basic blocks.

## Important APIs/Data Structures
Uses `gcc_jit_context_set_bool_allow_unreachable_blocks`, exported function `test_fn`, and two blocks `a` and `b`, where the second is intentionally unreachable.

## Control Flow
`create_code` enables the allow-unreachable-blocks option, emits a function whose initial block immediately returns, then emits a second block that also returns but has no incoming edges. `verify_code` only checks that compilation succeeded.

## Dependencies
Depends on `libgccjit.h`, `harness.h`, and standard headers.

## Integration Points
This file is a validator-policy test rather than a semantic code-generation case.

## Risks
If the validator ignores the context option, compilation fails even though the file is intentionally constructing unreachable CFG structure.

## Test/Build Signals
The signal is a non-null compile result proving the unreachable-block validator was bypassed as requested.
