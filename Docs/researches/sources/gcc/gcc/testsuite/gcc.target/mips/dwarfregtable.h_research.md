# Research: sources/gcc/gcc/testsuite/gcc.target/mips/dwarfregtable.h

## Purpose
Implements the runtime oracle for the MIPS DWARF register-size-table tests. It builds an expected table, invokes `__builtin_init_dwarf_reg_size_table`, and aborts if GCC populates the architecture-specific unwind register sizes incorrectly.

## Important APIs/Data Structures
Macros: `DWARF_FRAME_REGISTERS`. Target-facing attributes or type annotations: `__mode__(__unwind_word__`. Defined functions: `main`. Key file-scope objects or value carriers: `DWARF_FRAME_REGISTERS`, `return`.

## Control Flow
Runtime control flow is linear. `main` initializes the DWARF register-size table, compares it to the expected reference buffer, and aborts immediately if any byte differs.

## Dependencies
The file depends primarily on GCC's testsuite harness and the selected target backend; there are no additional in-scope project dependencies.

## Integration Points
Included directly by the numbered `dwarfregtable-*.c` variants, which change options such as ABI and FP width while reusing this runtime check. The header is effectively the shared executable body for that test family.

## Risks
The dominant risk is backend-output drift: these tests are intentionally tiny, so equivalent code-generation changes can require expectation updates.

## Test/Build Signals
Runtime oracle: mismatch triggers `abort`/`assert`; success is silent or prints a minimal confirmation string.
