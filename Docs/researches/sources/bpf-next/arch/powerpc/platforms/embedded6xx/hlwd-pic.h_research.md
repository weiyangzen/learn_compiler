# Research: sources/bpf-next/arch/powerpc/platforms/embedded6xx/hlwd-pic.h

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/embedded6xx/hlwd-pic.h`
Purpose: declarations for Wii Hollywood PIC support.

Important symbols/configuration: probe, IRQ getter, quiesce.

Dependencies: Wii board code.

Integration role: simple public surface for `hlwd-pic.c`.

Risks: none.

Study notes: exported API is intentionally smaller than Flipper’s because Hollywood PIC does not expose reset/button helpers here.
