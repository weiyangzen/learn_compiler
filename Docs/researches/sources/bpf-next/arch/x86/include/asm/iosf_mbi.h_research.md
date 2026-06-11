# Research: sources/bpf-next/arch/x86/include/asm/iosf_mbi.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/iosf_mbi.h`
Defines Intel IOSF mailbox offsets/opcodes/unit IDs and the full public mailbox/P-Unit/PMIC arbitration API, with warning stubs when disabled. It integrates fabric register access with PMIC bus coordination and notifier chains; study the sleeping vs atomic access split carefully because some APIs lock mutexes while raw read/write paths are spinlock-based.
