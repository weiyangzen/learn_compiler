# Research: sources/gcc/gcc/testsuite/gcc.dg/rtl/arm/ldrd-peepholes.c

## Purpose
This file is a GCC testsuite RTL testcase for `ldrd-peepholes.c`. It is exercised through DejaGnu as a `compile { target arm*-*-*` testcase and keeps its expected behavior close to the source via directives or assertions. The stated source-level intent is: Test file contains testcases that are there to check. 1) Each peephole generates the expected patterns. 2) These patterns match the expected define_insns and generate ldrd/strd. 2) Memory alias information is not lost in the peephole transformation. I don't check the peephole pass on most of the functions here but just check the correct assembly is output. The ldrd/strd peepholes only generate a different pattern to the ldm/stm peepholes in some specific cases, and those are checked. The exceptions are tested by the crafted testcases at the end of this file that are named in the pattern foo_x[[:digit:]]. The first testcase (foo_mem_11) demonstrates bug 88714 is fixed by checking that both alias sets in the RTL are preserved. All other testcases are only checked to see that they generate a LDRD or STRD instruction accordingly., Example of bugzilla 88714 -- memory aliasing info needs to be retained.. It exercises GCC's textual RTL front end or pass hooks, ensuring a specific pass pipeline accepts, rejects, or transforms hand-written RTL in a target-sensitive way. The visible callable surface centers on testcase, entry, crtl, __RTL, peep2_find_free_register, gen_operands_ldrd_strd. Scenario-shaping options include -O3 -marm -fdump-rtl-peephole2.

## Important APIs/data structures
- Functions declared or defined here: testcase, entry, crtl, __RTL, peep2_find_free_register, gen_operands_ldrd_strd.

## Control flow
Execution and compiler pressure flow through testcase, entry, crtl, __RTL, peep2_find_free_register, gen_operands_ldrd_strd. Visible statement structure includes 1 `if`, 2 `for`, 2 `while`. Post-compile validation is driven by artifact scans such as ldm, stm. For RTL tests, the apparent flow in the source is partly declarative: GCC parses the embedded RTL function bodies, then specific passes are expected to accept or reject them at the named pipeline stage.

## Dependencies
Compiler-pass dependencies are selected with options such as -O3 -marm -fdump-rtl-peephole2. Because it uses textual RTL, it depends on GCC's RTL reader, pass naming, and target back-end invariants staying compatible with the encoded form.

## Integration points
`dg-do` contributes compile { target arm*-*-*. `dg-options` contributes -O3 -marm -fdump-rtl-peephole2. `dg-require-effective-target` contributes arm_arm_ok, arm_ldrd_strd_ok. `dg-skip-if` appears 1 time(s) to gate execution or validate the final compiler artifact. `dg-final` appears 12 time(s) to gate execution or validate the final compiler artifact. Artifact integration is expressed through scan patterns such as ldm, stm. The path `sources/gcc/gcc/testsuite/gcc.dg/rtl/arm/ldrd-peepholes.c` is integrated through the standard `gcc.dg` DejaGnu harness.

## Risks
Target or environment gating shows architecture, runtime, or debug-format sensitivity. Pattern scans over dumps or assembly are brittle when pass names, dump formatting, or symbol spelling changes. Textual RTL cases are especially sensitive to pass ordering, target-specific constraints, and the accepted grammar for embedded RTL.

## Test/build signals
Build/test signal summary: 443 source lines, 15403 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 2 `dg-require-effective-target` marker(s), 1 `dg-skip-if` marker(s), 12 `dg-final` marker(s), artifact scan coverage, RTL reader or pass coverage.
