# Research: sources/bpf-next/arch/mips/include/asm/sn/sn0/kldir.h

Source group: `group-000784-e89c51c8c4ed`
Grouped report: `Docs/researches/groups/group-000784-e89c51c8c4ed_research.md`

## `sources/bpf-next/arch/mips/include/asm/sn/sn0/kldir.h`
- Purpose: SN0-specific low-memory directory layout and fixed offsets/counts for launch, KLCONFIG, NMI, GDA, symmon stack, and other boot structures.
- Important symbols: `IP27_*_OFFSET/SIZE/COUNT/STRIDE`, `IO6_GDA_*`, and NMI register/eframe offsets.
- Integration: used by PROM and kernel to agree on where critical per-node low-memory structures live during boot and runtime.
- Risks/study notes: comments document both boot-only and permanent memory maps; some constants are only valid under `PROM`, reinforcing that this is a shared firmware/kernel schema rather than generic kernel code.
