# Research: sources/bpf-next/include/linux/ftrace_regs.h

Source group: `group-003759-1234ac02f2b3`
Grouped report: `Docs/researches/groups/group-003759-1234ac02f2b3_research.md`

## `sources/bpf-next/include/linux/ftrace_regs.h`
Purpose: abstraction layer over per-arch ftrace register capture, letting common code access IP/args/SP/retval/frame pointer without knowing layout. Key symbols/configuration: default `struct __arch_ftrace_regs { struct pt_regs regs; }`, macros like `ftrace_regs_get_instruction_pointer()`, and `ftrace_partial_regs_update()` fallback; override path is `HAVE_ARCH_FTRACE_REGS`. Dependencies/integration: bridges `ftrace.h` common logic to arch-specific `pt_regs` conventions. Risks/study notes: consumers must not assume raw layout; partial-reg update semantics matter when livepatch/direct-return code mutates temporary `pt_regs`.
