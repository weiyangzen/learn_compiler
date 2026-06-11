# Research: sources/bpf-next/drivers/video/fbdev/via/global.h

Source group: `group-003504-be84511ceb70`
Grouped report: `Docs/researches/groups/group-003504-be84511ceb70_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/global.h`
- Purpose: Umbrella header for the VIA framebuffer driver.
- Important symbols/configuration: Pulls in most VIA subsystems (`viafbdev.h`, `chip.h`, `accel.h`, `share.h`, `dvi.h`, `viamode.h`, `hw.h`, `lcd.h`, `ioctl.h`, `via_utility.h`, `vt1636.h`, `tblDPASetting.h`) and declares the globals defined in `global.c`.
- Dependencies: fbdev core, PCI/IO helpers, proc/console/timer headers, optional `olpc` helper on x86.
- Integration role: Gives nearly every VIA source file a shared namespace and type universe, simplifying inclusion at the cost of tight coupling.
- Risks: High transitive coupling and large include surface make the driver hard to reason about locally; many files rely on globals instead of narrow interfaces.
- Study notes: This header is the best quick summary of what the VIA driver considers “core” subsystems.
