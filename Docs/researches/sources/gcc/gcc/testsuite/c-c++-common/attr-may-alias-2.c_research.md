# Research: sources/gcc/gcc/testsuite/c-c++-common/attr-may-alias-2.c

## Purpose
We used to reject this because types differentiating only in TYPE_REF_CAN_ALIAS_ALL were deemed incompatible. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. The interesting compiler surface is attribute handling rather than ordinary program behavior.

## Important APIs and Data Structures
- Functions under test: `f`.
- Attribute-related surface: `__attribute__`.
- Named types or declarations that carry the scenario: `struct sockaddr`, `struct __attribute__`.
- File-scope state worth noticing: `struct sockaddr;`.

## Control Flow
The file has only lightweight executable structure. Compilation itself is the assertion, so the control-flow shape mainly exists to anchor warnings, errors, or optimizer dumps on stable source lines.

## Dependencies
- The file has minimal explicit dependencies beyond the default GCC testsuite harness.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/attr-may-alias-2.c`, so exact source spelling and line placement are part of the contract.

## Risks
- The main risk is semantic drift between the test's narrow expectation and later compiler changes that preserve user-visible behavior but alter internal form.

## Test and Build Signals
- Harness mode: `compile`.
