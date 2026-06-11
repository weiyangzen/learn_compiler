# Research: sources/bpf-next/include/video/trident.h

Source group: `group-003890-15e893433432`
Grouped report: `Docs/researches/groups/group-003890-15e893433432_research.md`

## `sources/bpf-next/include/video/trident.h`
Mostly constant definitions for Trident framebuffer support: debug/output macros, supported PCI IDs, register indices across sequencer/CRTC/graphics blocks, and graphics-engine MMIO offsets/ROPs. It serves as the symbolic map for `tridentfb`; risks are sparse abstraction, historical chip-ID quirks (`CYBER9382`/`CYBER9385` comments), and potential name collisions like `STATUS`.
