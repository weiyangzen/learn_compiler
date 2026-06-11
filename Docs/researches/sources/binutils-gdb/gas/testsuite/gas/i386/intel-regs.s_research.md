# Research: sources/binutils-gdb/gas/testsuite/gas/i386/intel-regs.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/intel-regs.s`
Purpose: tests Intel-syntax register-token recognition across modes, architecture directives, and invalid-looking-but-parsable names. Important symbols/config: `tmm1`, legacy/extended GPRs, segment/FPU/control/debug/test/MMX/XMM/YMM/ZMM registers, `.arch` transitions from `i286` to `generic64`; integration role: validates lexer/parser handling of register keywords under mode/ISA constraints; risks/study notes: many lines likely intentionally produce different diagnostics depending on current `.arch`, so token recognition and semantic validation are both in play.
