# Research: sources/bpf-next/arch/powerpc/platforms/embedded6xx/gamecube.c

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/embedded6xx/gamecube.c`
Purpose: GameCube machine definition and minimal board control.

Important symbols/configuration: `define_machine(gamecube)`, reset/power-off/halt loops, `gamecube_probe()` enabling USB Gecko debug, `gamecube_shutdown()` quiescing Flipper PIC, and OF population for `"nintendo,flipper"` children.

Dependencies: Flipper PIC, USB Gecko udbg, OF platform bus, `pm_power_off`.

Integration role: binds Nintendo-specific interrupt, reset, and debug hooks into the generic PPC machine framework.

Risks: power-off is just an infinite spin; real power control is absent. Reset relies entirely on Flipper hardware reset write.

Study notes: intentionally thin; the real hardware logic lives in `flipper-pic.c` and `usbgecko_udbg.c`.
