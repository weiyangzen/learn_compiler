# Research: sources/bpf-next/drivers/video/fbdev/sis/sis_main.c

Source group: `group-003501-c83da4db70e2`
Grouped report: `Docs/researches/groups/group-003501-c83da4db70e2_research.md`

## `sources/bpf-next/drivers/video/fbdev/sis/sis_main.c`
- Main `sisfb` fbdev driver implementation for SiS/XGI chips. It owns boot/module parameter parsing, PCI probe/remove, VRAM/MMIO mapping, mode selection, register programming, CRT/LCD/TV detection, fbdev callbacks, legacy ioctl ABI, offscreen heap management, and limited card POST for uninitialized boards.
- Core entry points are `sisfb_probe()`, `sisfb_remove()`, `sisfb_init()` / `sisfb_init_module()`, and the `fb_ops` table `sisfb_ops`. Runtime display control flows through `sisfb_check_var()`, `sisfb_set_par()`, `sisfb_do_set_var()`, `sisfb_set_mode()`, `sisfb_pre_setmode()`, and `sisfb_post_setmode()`.
- Important configuration/state plumbing:
  - Global boot/module params are copied into per-device `struct sis_video_info` in `sisfb_probe()`.
  - Device selection and defaults depend on `sisbios_mode[]`, `sisfb_vrate[]`, LCD tables, and CRT2/TV tables from `sis_main.h`.
  - Output selection is represented by `vbflags`/`vbflags2` and `currentvbflags`; refresh tracking uses `rate_idx`, `refresh_rate`, and `sisfb_lastrates[]`.
- Dependencies are heavy and hardware-facing: Linux fbdev/PCI/memory APIs plus many helper routines and register macros from `sis.h`, `init301.h`, and the mode-setting library behind calls like `SiSSetMode()`, `SiS_HandleDDC()`, `SiS_GetModeID_*()`, `sisfb_mode_rate_to_dclock()`, and register accessors such as `SiS_SetReg*`.
- Integration role:
  - Bridges firmware/ROM data, PCI resources, and raw register programming into the generic fbdev interface.
  - Exposes a userspace control surface via `FBIO_ALLOC`, `FBIO_FREE`, `FBIOGET_VBLANK`, and several `SISFB_*` ioctls used by older X/DRI stacks.
  - Maintains a global-compatible heap (`sisfb_heap`) for legacy consumers while storing per-card heap state in `struct sis_video_info`.
- High-risk areas:
  - Large amounts of chip/revision-specific “magic register” sequencing with little abstraction; regressions can be hardware-specific and silent.
  - ROM parsing and POST code use hard-coded offsets and model heuristics; failure paths can leave partially initialized hardware.
  - EDID parsing is minimal and trusts fixed offsets; malformed data only partly defended against.
  - Heap allocator is simple linked-list management with global first-card fallback; correctness depends on legacy callers using offsets exactly.
  - Many mode/output decisions rely on mutable global defaults plus per-device overrides, making init order and parameter interactions easy to misread.
- Study notes:
  - Read the file in phases: parameter parsing and mode lookup, display detection/DDC, fbdev callbacks, heap allocator, then POST/probe.
  - `sisfb_validate_mode()` and `sisfb_search_refresh_rate()` are the key gates from requested mode to hardware-legal mode.
  - `sisfb_pre_setmode()` and `sisfb_post_setmode()` are the most important register programming wrappers around `SiSSetMode()`.
