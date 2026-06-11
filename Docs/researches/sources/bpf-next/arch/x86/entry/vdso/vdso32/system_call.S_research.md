# Research: sources/bpf-next/arch/x86/entry/vdso/vdso32/system_call.S

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/entry/vdso/vdso32/system_call.S`
- Purpose and key symbols: 32-bit vDSO fast syscall entry `__kernel_vsyscall`; selects `int $0x80`, `sysenter`, or `syscall` via `ALTERNATIVE`, preserves enough state for all return conventions, and exposes `int80_landing_pad`.
- Dependencies, integration, risks, study notes: tightly coupled to compat entry assembly and `do_fast_syscall_32` landing-pad expectations; comments show compatibility with historically broken Android Bionic inline sequences, so instruction ordering is ABI-significant.
