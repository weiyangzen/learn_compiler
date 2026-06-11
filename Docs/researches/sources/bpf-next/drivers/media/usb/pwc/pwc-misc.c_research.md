# Research: sources/bpf-next/drivers/media/usb/pwc/pwc-misc.c

Source group: `group-002267-88f708c8bda1`
Grouped report: `Docs/researches/groups/group-002267-88f708c8bda1_research.md`

## `sources/bpf-next/drivers/media/usb/pwc/pwc-misc.c`
- Purpose: misc shared data and camera-family construction helpers.
- Important symbols: `pwc_image_sizes`, `pwc_get_size()` chooses the largest supported mode fitting a request, `pwc_construct()` sets `image_mask`, control interface, endpoint, and frame header/trailer sizes by codec family.
- Dependencies: `pwc.h` macros like `DEVICE_USE_CODEC1/3`, `PSZ_*`, `TOUCAM_*`.
- Integration role: foundational parameter setup used during probe and format negotiation.
- Risks: `pwc_get_size()` silently falls back to smallest supported mode if nothing fits; that behavior affects `TRY_FMT`/`S_FMT`.
- Study notes: `image_mask` is the authoritative per-family resolution capability bitmap within this subset.
