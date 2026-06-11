# Research: sources/bpf-next/arch/powerpc/include/asm/sstep.h

Source group: `group-000816-01d56537312d`
Grouped report: `Docs/researches/groups/group-000816-01d56537312d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/sstep.h`
- Instruction analysis and software single-step emulation interface.
- It classifies instructions (`enum instruction_type`), defines numerous flag bits for loads/stores/branches/barriers/cache ops/VSX/prefixed instructions, describes `struct instruction_op`, and declares `analyse_instr()`, `emulate_update_regs()`, `emulate_step()`, `emulate_loadstore()`, and `emulate_dcbz()`.
- Dependencies include `asm/inst.h`, `pt_regs`, and `ppc_inst_t` from register headers. Integration is with ptrace/debugger breakpoints, trap handlers, and software emulation of instructions that cannot execute directly.
- Risks/study notes: the file explicitly forbids emulating certain control-flow-sensitive instructions like `mtmsrd` clearing `MSR_RI` and `rfid`; prefixed instruction support and VSX flag handling are key modern audit areas.
