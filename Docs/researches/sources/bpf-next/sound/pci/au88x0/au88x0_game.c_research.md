# Research: sources/bpf-next/sound/pci/au88x0/au88x0_game.c

Source group: `group-004238-9c5d04f4cbe7`
Grouped report: `Docs/researches/groups/group-004238-9c5d04f4cbe7_research.md`

## `sources/bpf-next/sound/pci/au88x0/au88x0_game.c`
Purpose: Optional gameport support for AU88x0 cards via the Linux gameport subsystem.

Important symbols/configuration: `vortex_game_read`, `vortex_game_trigger`, `vortex_game_cooked_read`, `vortex_game_open`, `vortex_gameport_register/unregister`. Controlled by `CONFIG_GAMEPORT` reachability.

Dependencies: `linux/gameport.h`, device MMIO registers `VORTEX_GAME_LEGACY`, `VORTEX_GAME_AXIS`, `VORTEX_CTRL2`, and the driver’s `vortex_t`.

Integration role: ancillary non-audio feature, attached during card setup if configured.

Risks: cooked/raw switching depends on a fixed `msleep(20)` settle delay. The code returns `-ENOSYS` stubs when gameport support is unavailable, so callers need to tolerate absence.

Study notes: analog axes returning `AXIS_RANGE` are normalized to `-1`, which is the sentinel for “invalid/not present.”
