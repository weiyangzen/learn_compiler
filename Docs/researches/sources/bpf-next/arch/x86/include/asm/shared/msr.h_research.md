# Research: sources/bpf-next/arch/x86/include/asm/shared/msr.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/shared/msr.h`
- Minimal shared MSR helpers for boot code: `struct msr`, `raw_rdmsr()`, and `raw_wrmsr()`.
- Purpose is explicit separation from full kernel `rdmsr()/wrmsr()` because trace/exception infrastructure is unavailable early. Risk is lack of fault handling; callers must know the MSR is safe.
