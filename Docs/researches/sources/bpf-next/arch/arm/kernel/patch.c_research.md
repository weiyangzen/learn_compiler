# Research: sources/bpf-next/arch/arm/kernel/patch.c

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/patch.c`
- Purpose: runtime instruction patching for kernel/module text with MMU-aware remapping and I-cache maintenance.
- Important symbols/config: `patch_map()`/`patch_unmap()`, `__patch_text_real()`, stopped-machine wrapper `patch_text()`, local `struct patch`.
- Dependencies: fixmap mappings, strict RWX configs, Thumb/ARM opcode conversion helpers, `stop_machine_cpuslocked()`.
- Integration role: lowest-level text modification path used by jump labels, kgdb, alternatives, and other runtime patchers.
- Risks: Thumb-2 halfword placement and cross-page patching are subtle; MMU/no-MMU paths differ; correct cache/TLB maintenance is critical.
- Study notes: runtime patching uses a stop-machine rendezvous, while early/direct patching helpers can bypass that when the machine is already stopped.
