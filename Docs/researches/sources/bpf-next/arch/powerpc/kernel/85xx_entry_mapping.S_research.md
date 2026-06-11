# Research: sources/bpf-next/arch/powerpc/kernel/85xx_entry_mapping.S

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/kernel/85xx_entry_mapping.S`
Purpose: early low-level Book3E/85xx assembly to discover the current TLB entry, invalidate all others, install a temporary mapping, switch address spaces, and finally build either boot or kexec execution mappings. Dependencies/integration: manipulates MAS0-7, PID SPRs, TLB0/TLB1, MSR/SRR0/SRR1, and compile-time mode macros like `ENTRY_MAPPING_BOOT_SETUP`/`ENTRY_MAPPING_KEXEC_SETUP`; risk/study note: this code is translation-off/exception-sensitive bootstrap logic where entry selection, IPROT handling, and exact TLB invalidation ordering are the critical things to study.
