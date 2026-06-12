# Research: sources/gcc/gcc/testsuite/gcc.target/cris/peep2-andu2.c

## Purpose
This target-specific regression test exists to originally used to test the "andu" peephole2 trivially, register operand. Due to reload changes (r186861), the suboptimal sequence isn't generated and the peephole2 doesn't trig for this trivial code anymore. Another minimal sequence is generated, where the constant is loaded to a free register first. Instead another case is exposed; handled by the "andqu" peephole2, trigged by and_peep2_q (the andq and scan-assembler-not-movu.b lines above). It keeps that behavior pinned against future backend changes.

## Important APIs/Data Structures
- Defined functions/entry points: `and_peep2_hi, and_peep2_qi, and_peep2_q`.
- Harness mode: `assemble` with options `"-O2 -save-temps"`.
- Backend assertions are expressed through dg-final scan directives (scan-assembler=5, scan-assembler-not=3).

## Control Flow
The compiler mainly needs to lower `and_peep2_hi, and_peep2_qi, and_peep2_q`. There is little or no interesting runtime behavior; instead, the test relies on the generated assembly matching the dg-final scan expectations after optimization.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `cris` target backend selected by the path.

## Integration Points
The case exercises the CRIS backend, especially instruction selection, scheduling, peephole passes, and version-gated assembler output.

## Risks
CRIS results are often tied to ISA-version switches, delay-slot filling, peephole rewrites, and exact assembler text. The scan-based oracle is brittle if instruction spelling or harmless scheduling changes.

## Test/Build Signals
DejaGnu requests `assemble`. Key options are `"-O2 -save-temps"`. Pass/fail is partly determined by dg-final assembler scans.
