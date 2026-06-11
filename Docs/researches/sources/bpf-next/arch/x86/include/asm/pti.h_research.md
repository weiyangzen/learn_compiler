# Research: sources/bpf-next/arch/x86/include/asm/pti.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/pti.h`
- Tiny Page Table Isolation interface. Declares `pti_init()`, `pti_check_boottime_disable()`, and `pti_finalize()` under `CONFIG_MITIGATION_PAGE_TABLE_ISOLATION`.
- Integration role is early boot / MMU mitigation orchestration. Risk is asymmetric stubbing: only `pti_check_boottime_disable()` gets a no-op fallback here, so users of the other symbols must already be behind matching config guards.
