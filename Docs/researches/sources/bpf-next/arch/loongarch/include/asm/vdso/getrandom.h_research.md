# Research: sources/bpf-next/arch/loongarch/include/asm/vdso/getrandom.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/vdso/getrandom.h`
- Purpose/keys: inline VDSO fallback wrapper `getrandom_syscall()` issuing `syscall 0` with LoongArch argument registers.
- Deps/role: used by VDSO getrandom implementation when it must drop to the kernel.
- Risks/notes: clobber list explicitly names temp registers; syscall register contract must match kernel ABI exactly.
