# Research: sources/bpf-next/arch/x86/include/asm/elfcore-compat.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/elfcore-compat.h`
- Purpose: compat core-dump register/status layout support on amd64.
- Important symbols: `compat_elf_gregset_t`, `struct i386_elf_prstatus`, `PRSTATUS_SIZE`, `SET_PR_FPVALID`.
- Dependencies/integration: depends on whether current task is true 32-bit IA32 vs x32/64-bit-reg compat.
- Risks/study notes: layout selection is dynamic based on current task mode, so dump writers must honor these macros rather than hardcoding sizes.
