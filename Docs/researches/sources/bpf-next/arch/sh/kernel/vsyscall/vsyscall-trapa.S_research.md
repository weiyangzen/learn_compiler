# Research: sources/bpf-next/arch/sh/kernel/vsyscall/vsyscall-trapa.S

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/kernel/vsyscall/vsyscall-trapa.S`
- Purpose: assembly source for the actual SH vDSO syscall gateway plus inclusion of signal trampolines.
- Important symbols: `__kernel_vsyscall` is just `trapa #0x10` plus `nop`; also defines `.eh_frame` unwind info and includes `vsyscall-sigreturn.S`.
- Dependencies/integration: linked by `vsyscall.lds.S`; exported symbols become user ABI.
- Risks/study notes: deliberately tiny ABI stub; any instruction reordering changes user-visible entrypoint semantics.
