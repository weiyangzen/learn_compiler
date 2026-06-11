# Research: sources/bpf-next/arch/x86/kvm/vmx/posted_intr.h

Source group: `group-000943-746cf84549c4`
Grouped report: `Docs/researches/groups/group-000943-746cf84549c4_research.md`

## `sources/bpf-next/arch/x86/kvm/vmx/posted_intr.h`
- Purpose: declarations and one helper for posted-interrupt support.
- Important symbols: exported APIs for PI load/put, wakeup handler init, IRTE update, and bypass startup; `pi_find_highest_vector()` scans `pi_desc->pir` for the highest pending vector.
- Dependencies/config: pulls in bitmap/find helpers plus `asm/posted_intr.h` for `struct pi_desc`.
- Integration role: thin public interface for VMX/TDX code that wants posted-interrupt services without depending on `posted_intr.c` internals.
- Risks: `pi_find_highest_vector()` hardcodes 256 interrupt vectors, matching x86 APIC semantics.
- Study notes: use this as the index of runtime hooks; the meaningful behavior lives in `posted_intr.c`.
