# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-specific-reg.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-specific-reg.s`
Purpose: exhaustive tests for instructions with architecturally fixed register roles. Important items: `.irp` over low and high GPRs for string ops, `mwait/monitor`, `vmload/vmrun/vmsave`, `invlpga`, `skinit`, plus `blendvpd/blendvps/pblendvb` over all XMM regs. Integration role: assembler enforcement of special-register requirements. Risks/study notes: high-value reference for instructions whose textual operand freedom is narrower than ordinary GPR syntax suggests.
