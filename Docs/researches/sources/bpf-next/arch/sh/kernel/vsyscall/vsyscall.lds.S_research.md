# Research: sources/bpf-next/arch/sh/kernel/vsyscall/vsyscall.lds.S

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/kernel/vsyscall/vsyscall.lds.S`
- Purpose: linker script for the one-page SH vDSO shared object.
- Important symbols/config: entrypoint `__kernel_vsyscall`; forces dynamic sections, text, notes, unwind data, and useless writable sections into one read/exec PT_LOAD; version script exports only `__kernel_vsyscall`, `__kernel_sigreturn`, and `__kernel_rt_sigreturn`.
- Dependencies/integration: used both for `-shared` and `-r` links, hence the fixed `. = 0x400` gap for dynamic symbol tables.
- Risks/study notes: page-size/layout budget is tight; PHDR choices are explicit to keep a single read-only load segment.
