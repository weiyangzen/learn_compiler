# Research: sources/gcc/gcc/testsuite/gcc.target/arc/code-density-flag.c

## Purpose
This file is a focused ARC backend regression. Top comment context: Produce code-dense instructions and the assembler must * * be okay with it. An example would be: * * * * sub_s r3, r1, r3 * * * * While generally for _short instructions_ , it is not * * allowed to have different registers as the first and * * second operands, the code-dense mode allows it. * * This test is about the fact that if "-mcode-density" is * * passed to gcc driver as the flag, "as" must receive it * * as well, else it is going to choke on such encodings..

## Important APIs/data structures
Named functions or wrappers include f1, f2. Typedef surface includes uint64_t. File-scope objects that shape the test include uint64_t. Instruction mnemonics referenced by directives include sub_s.

## Control flow
The file keeps control flow minimal: 1 `while` loop(s), assembler scan directives. That reduction is deliberate so GCC's combine, vector, addressing, or prologue/epilogue logic is the only meaningful variable under test.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks.

## Integration points
Integration is between reduced ARC-specific C or assembly patterns and the backend passes responsible for combines, hazards, instruction length, and subtarget feature selection.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. ARC hazard, branch, and compact-encoding tests are particularly vulnerable to scheduler or combine regressions.

## Test/build signals
`dg-do`: assemble. `dg-options`: "-mcpu=em_mini -mcode-density". Skip/target gating is present through 1 directive(s). `dg-final` checks: 1 directive(s), including { dg-final { scan-assembler "sub_s\\s+r3,r1,r3" } }. Primary signal: compile or assemble success plus the exact `scan-assembler` or diagnostic expectations embedded in the file.
