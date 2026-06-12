# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/ms-sysv/do-test.S

## Purpose
- Implements the assembly-side proxy used by the Microsoft-vs-System-V ABI preservation test.

## Important APIs/Data Structures
- Locally defined macros/constants include `FUNC_BEGIN`, `FUNC_END`.

## Control Flow
- regs_to_mem and mem_to_regs shuttle the callee-saved integer/SSE register set between hardware state and the test_data buffer.
- do_test_unaligned and do_test_aligned assert the incoming stack shape before tailing into do_test_body in the C harness.

## Dependencies
- This helper is consumed by neighboring ABI tests rather than normally being run on its own.
- The code assumes an x86-64 environment and uses target-specific scalar/vector types and register-capture helpers when present.

## Integration Points
- Belongs to gcc.target/x86_64/abi, where the same baseline headers and asm wrappers are reused across many ABI classification tests.
- Its assertions or declarations feed directly into GCC testsuite pass/fail status, so failures usually indicate a calling-convention or layout regression rather than application logic breakage.

## Risks
- The test encodes the SysV x86-64 ABI quite literally, so changes in register capture helpers or target feature gating can produce widespread failures.

## Test/Build Signals
- No file-local dg-* directive; this source acts as a shared helper.
