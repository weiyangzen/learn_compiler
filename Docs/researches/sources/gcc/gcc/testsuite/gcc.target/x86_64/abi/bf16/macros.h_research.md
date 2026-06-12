# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/bf16/macros.h

## Purpose
- Supplies the macro-generated check machinery used by the bf16 size/alignment and aggregate-layout tests, keeping the data-model assertions compact but exhaustive.

## Important APIs/Data Structures
- Important APIs are the aggregate- and scalar-check macros that instantiate temporary structs/unions and assert expected `sizeof`, `_Alignof`, and array-layout results.

## Control Flow
- The header contributes macro bodies only. Each consuming test expands them inside `main` or `do_test`, which turns these declarative fragments into repeated assertion code over many types.

## Dependencies
- Consumers depend on standard C layout operators like `sizeof`, `_Alignof`, and field offset rules, with all expectations parameterized externally through `defines.h`.

## Integration Points
- This header is shared infrastructure for the `bf16` tests rather than a standalone test case, so regressions here would fan out across many listed sources in the same family.

## Risks
- Macro-heavy infrastructure is hard to debug: expansion context affects diagnostics, and one subtle precedence or declaration issue can cascade into many apparently unrelated test failures.

## Test/Build Signals
- Primary signal is successful execution through the family harness: `do_test` completes, assertions stay quiet, and the header-provided `main` returns normally.
