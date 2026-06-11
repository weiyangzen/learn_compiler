# Research: sources/bpf-next/arch/x86/entry/syscalls/Makefile

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/entry/syscalls/Makefile`
- Purpose and key symbols: build rules for generating syscall number headers and switch tables from `syscall_32.tbl` and `syscall_64.tbl`; central commands are `syshdr`, `systbl`, and `xen-hypercalls`.
- Dependencies, integration, risks, study notes: outputs generated ABI headers under `arch/.../include/generated/{asm,uapi}/asm`, feeding both kernel dispatch code and exported UAPI numbers; changing table contents or `abis/offset/prefix` arguments directly changes userspace ABI definitions and generated dispatch include files.
