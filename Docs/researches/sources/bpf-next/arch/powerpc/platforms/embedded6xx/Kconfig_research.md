# Research: sources/bpf-next/arch/powerpc/platforms/embedded6xx/Kconfig

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/embedded6xx/Kconfig`
Purpose: board selection menu for embedded 6xx/7xx/7xxx platforms.

Important symbols/configuration: umbrella `EMBEDDED6xx` depends on `PPC_BOOK3S_32 && BROKEN_ON_SMP`; board options include Linkstation, StorCenter, Holly, MVME5100, GameCube, Wii, and USB Gecko debug. Bridge helper symbols (`TSI108_BRIDGE`, `MPC10X_BRIDGE`, `GAMECUBE_COMMON`) encode shared infrastructure.

Dependencies: Kconfig only.

Integration role: declares which board families reuse MPIC, indirect PCI, udbg, and common Nintendo interrupt code.

Risks: `BROKEN_ON_SMP` signals these platforms are effectively UP-only overall, despite some files containing SMP-adjacent logic elsewhere.

Study notes: this menu explains why certain source files are grouped via shared symbols rather than separate subdirectories.
