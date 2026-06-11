# Research: sources/bpf-next/include/linux/vgaarb.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/vgaarb.h`
Purpose: VGA arbitration API for systems with multiple VGA devices. Important symbols: resource bitmasks, get/put/default-device APIs, client register/unregister, convenience wrappers, CONFIG stubs. Dependencies: PCI and generic VGA definitions. Integration role: serializes access to legacy VGA IO/MEM decode and default routing. Risks: arbitration only matters when CONFIG_VGA_ARB is enabled; resource masks distinguish legacy vs normal access and must be requested appropriately. Study notes: `vga_get_interruptible/uninterruptible` are simple wrappers over the main lock-acquisition API.
