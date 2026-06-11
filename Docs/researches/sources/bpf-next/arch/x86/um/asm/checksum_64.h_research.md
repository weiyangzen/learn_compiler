# Research: sources/bpf-next/arch/x86/um/asm/checksum_64.h

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/asm/checksum_64.h`
Purpose: 64-bit-specific checksum support. Important symbols: `add32_with_carry()`, external `ip_compute_csum()`. Integration role: thin 64-bit backend, delegating some implementation elsewhere. Risks/study notes: much less self-contained than 32-bit version; only visible local logic is helper carry accumulation.
