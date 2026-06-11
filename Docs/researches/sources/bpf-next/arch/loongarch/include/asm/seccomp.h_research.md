# Research: sources/bpf-next/arch/loongarch/include/asm/seccomp.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/seccomp.h`
- Purpose/keys: seccomp audit architecture identifiers and names for 32/64-bit LoongArch, with `SECCOMP_ARCH_NATIVE_NR = NR_syscalls`.
- Deps/role: connects syscall filtering/auditing to LoongArch syscall ABI.
- Risks/notes: syscall count and arch ID must stay aligned with uapi syscall tables.
