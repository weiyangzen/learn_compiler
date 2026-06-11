# Research: sources/bpf-next/arch/x86/include/asm/jailhouse_para.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/jailhouse_para.h`
Declares `jailhouse_paravirt()` when `CONFIG_JAILHOUSE_GUEST` is enabled and otherwise returns false inline. This is a tiny platform-detection hook.
