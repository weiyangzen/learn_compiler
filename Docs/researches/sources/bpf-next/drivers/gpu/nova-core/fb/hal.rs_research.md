# Research: sources/bpf-next/drivers/gpu/nova-core/fb/hal.rs

Source group: `group-001849-1ba715252792`
Grouped report: `Docs/researches/groups/group-001849-1ba715252792_research.md`

## `sources/bpf-next/drivers/gpu/nova-core/fb/hal.rs`
- Purpose: HAL interface for framebuffer/MMU/display-related differences across chipsets.
- Important symbols: trait `FbHal` with sysmem flush page accessors, display support query, and VRAM size query; `fb_hal(chipset)` dispatcher.
- Dependencies: `Chipset`, BAR0.
- Integration role: shared backend for `SysmemFlush` and `FbLayout`.
- Risks: exact chipset matching is exhaustive only for currently-known variants.
- Study notes: unlike Falcon HAL, this one returns static trait objects, not heap-allocated ones.
