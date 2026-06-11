# Research: sources/bpf-next/arch/loongarch/include/asm/vdso/gettimeofday.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/vdso/gettimeofday.h`
- Purpose/keys: generic-gettimeofday VDSO support: syscall fallbacks for `gettimeofday`, `clock_gettime`, `clock_getres`, and direct hardware counter read `__arch_get_hw_counter()` via `rdtime.d`.
- Deps/role: plugs LoongArch into generic VDSO time code.
- Risks/notes: fallback path is syscall-only; fast counter read assumes 64-bit `rdtime.d` availability even in generic path.
