# Research: sources/bpf-next/arch/riscv/kernel/vmcore_info.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/vmcore_info.c`
Appends RISC-V-specific values to vmcoreinfo for crash dump tools: physical RAM base, virtual layout constants, KASLR offset, and current `satp`. `arch_crash_save_vmcoreinfo()` uses `VMCOREINFO_NUMBER()` and raw string append helpers.

Integration role is post-crash tooling support. ABI relevance is with kdump analysis tooling rather than runtime code.
