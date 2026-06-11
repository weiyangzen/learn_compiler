# Research: sources/bpf-next/drivers/video/fbdev/nvidia/nv_backlight.c

Source group: `group-003489-6908c2cf5a43`
Grouped report: `Docs/researches/groups/group-003489-6908c2cf5a43_research.md`

## `sources/bpf-next/drivers/video/fbdev/nvidia/nv_backlight.c`
- Purpose: optional backlight control for flat-panel NVIDIA devices via the Linux backlight subsystem.
- Important symbols: brightness range constants `MIN_LEVEL`, `MAX_LEVEL`, `LEVEL_STEP`; scaler `nvidia_bl_get_level_brightness()`; hardware write path `nvidia_bl_update_status()`; exported lifecycle `nvidia_bl_init()` / `nvidia_bl_exit()`.
- Dependencies: `struct nvidia_par` fields `FlatPanel`, `fpSyncs`, register blocks `PMC`, `PCRTC0`, `PRAMDAC`; fb core `bl_curve`; optional PowerMac gating under `CONFIG_PMAC_BACKLIGHT`.
- Integration role: `nvidia.c` calls init/remove only when module parameter `backlight` is enabled. It registers a `backlight_device`, installs a default curve, and maps user brightness changes to GPU register writes.
- Risks: hardware limits are described as guessed/safe rather than authoritative; unregister path assumes `info->bl_dev` is valid; update path returns success even when panel is absent; direct register writes have no locking visible here.
- Study notes: brightness value stored in `PMC 0x10F0` uses upper 16 bits as level and bit 31 as backlight enable; `fpcontrol` sync bits are restored from `par->fpSyncs` when brightness is nonzero.
