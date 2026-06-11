# Research: sources/bpf-next/arch/arm64/include/asm/vdso/getrandom.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/asm/vdso/getrandom.h`
Purpose: inline vDSO helper to invoke the `getrandom` syscall directly on arm64.

Important symbols/configuration: `getrandom_syscall()` binds arguments to `x0/x1/x2`, syscall number to `x8`, and executes `svc #0`.

Dependencies/integration: includes `asm/unistd.h`, `asm/vdso/vsyscall.h`, and `vdso/datapage.h`; intended for vDSO getrandom fast-path/fallback plumbing.

Risks/study notes: this is still a syscall trampoline, not a pure userspace RNG path.
