# Research: sources/bpf-next/arch/mips/kernel/syscalls/syscall_n64.tbl

Source group: `group-000789-40a9e770d821`
Grouped report: `Docs/researches/groups/group-000789-40a9e770d821_research.md`

## `sources/bpf-next/arch/mips/kernel/syscalls/syscall_n64.tbl`
- Purpose: authoritative syscall number map for the native n64 ABI.
- Important contents: four-column format `<nr> <abi> <name> <entry point>`; overwhelmingly routes straight to native `sys_*` handlers, with MIPS-specific entries such as `sysm_pipe`, `sys_rt_sigreturn`, and `__sys_sysmips`.
- Integration role: generator input for n64 headers and tables; defines the ABI contract exposed to userspace and dispatch tables used by arch syscall entry code.
- Risks: reserved ranges are used to stay aligned with other architectures; a few entries use special ABI labels like `common` (`set_mempolicy_home_node`), so consumers must interpret table format correctly.
- Study notes: compared with n32/o32, this table is the cleanest view of the native MIPS syscall surface.
