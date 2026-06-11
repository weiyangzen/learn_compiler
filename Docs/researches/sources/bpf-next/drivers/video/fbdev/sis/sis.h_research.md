# Research: sources/bpf-next/drivers/video/fbdev/sis/sis.h

Source group: `group-003500-74ad07814b7c`
Grouped report: `Docs/researches/groups/group-003500-74ad07814b7c_research.md`

## `sources/bpf-next/drivers/video/fbdev/sis/sis.h`
- Purpose: top-level internal header for the Linux SiS/XGI fbdev driver, combining hardware constants, register definitions, driver-private state, and shared prototypes.
- Important symbols: version triplet (`VER_MAJOR/MINOR/LEVEL`), debug helpers (`DPRINTK`, `SISFAIL`), PCI/fb accel IDs, register port constants (`SEQ_ADR`, `CRTC_ADR`, `VB_PART*`), SR/CR bit definitions, video-bridge runtime flags (`vbflags`) and static bridge flags (`vbflags2`), `enum _SIS_LCD_TYPE`, heap structs, and the large `struct sis_video_info`.
- Dependencies: includes `<video/sisfb.h>`, `vgatypes.h`, `vstruct.h`, Linux spinlock/fb types, and assumes `SiS_Private`/other SiS tables are defined elsewhere.
- Integration role: this is the cross-module contract for the whole driver. It binds init code, acceleration, heap management, PCI probing, and exported ioctl-facing state through `struct sis_video_info`.
- ABI/binary-tooling relevance: the private struct layout contains userspace-visible bookkeeping (`sisfb_info`, `sisfb_cmd`, `sisfb_id`) plus MMIO/VRAM mapping state and output selection flags; hardware register constants and bridge bitmasks are the low-level programming ABI.
- Risks: the header is very broad and mixes hardware definitions, mode logic, and runtime state; duplicated prototypes appear in multiple declaration blocks; many fields in `struct sis_video_info` are interdependent and mutable, so stale state bugs are plausible.
- Study notes: when analyzing behavior, separate `vbflags` (runtime-detected/current) from `vbflags2` (static bridge capability bits), and `current_*` display state from default/user-requested fields.
