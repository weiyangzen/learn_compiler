# Research: sources/binutils-gdb/gas/testsuite/gas/m68k/disperr.s

Source group: `group-000254-aea664fd4643`
Grouped report: `Docs/researches/groups/group-000254-aea664fd4643_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m68k/disperr.s`
- Purpose: tiny m68k GAS test case exercising function-style output with 68k frame setup plus 68881/68882 extended-precision moves.
- Important symbols: `_foo` is the only global entry; `_bar` is an unresolved external call target; `L1` is a local return label; the `gcc2_compiled.` and `___gnu_compiled_c:` markers mimic old GCC-emitted assembly.
- Key instructions/configuration: `link %a6,#-12` allocates a 12-byte frame; `fmovex %a6@(-12),%fp0` and `fmovex %fp0,%sp@-` exercise extended FP loads/stores with frame-relative and predecrement stack syntax; stack cleanup is split into `addqw #8,%sp` and `addqw #4,%sp`, which is notable because quick-add immediates are range-limited.
- Dependencies: relies on GAS m68k parser supporting Motorola/AT&T hybrid memory syntax like `%a6@(-12)` and `%sp@-`, plus FPU opcode support.
- Integration role: regression coverage for assembler handling of compiler-generated prologue/epilogue patterns mixed with FP stack traffic.
- Risks/study notes: the file is parser-focused, not behavior-validating; the split stack adjust suggests the exact encoding limits are part of what this testcase protects.
