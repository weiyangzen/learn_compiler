# Research: sources/bpf-next/arch/powerpc/platforms/embedded6xx/mpc10x.h

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/embedded6xx/mpc10x.h`
Purpose: shared constants and function declarations for MPC10x host bridge/EUMB platforms.

Important symbols/configuration: map A/B address windows, PCI config/data addresses, memory-controller registers, EUMB offsets, bridge device IDs, and AVR helper prototypes.

Dependencies: consumed by Linkstation/StorCenter and generic MPC10x helpers outside the prompt.

Integration role: hardware contract header for older embedded bridge-based boards.

Risks: this is foundational ABI: wrong map selection or offsets break PCI, interrupt acknowledge, or EUMB peripheral access.

Study notes: the map comments are high-value context for understanding hard-coded config addresses in board files.
