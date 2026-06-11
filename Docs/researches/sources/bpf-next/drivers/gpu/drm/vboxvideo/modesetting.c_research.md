# Research: sources/bpf-next/drivers/gpu/drm/vboxvideo/modesetting.c

Source group: `group-001818-7021af5fd27a`
Grouped report: `Docs/researches/groups/group-001818-7021af5fd27a_research.md`

## `sources/bpf-next/drivers/gpu/drm/vboxvideo/modesetting.c`
- Purpose: HGSMI helpers for screen info updates, input mapping updates, and retrieval of mode hints from the host.
- Important symbols: `hgsmi_process_display_info`, `hgsmi_update_input_mapping`, `hgsmi_get_mode_hints`.
- Dependencies/configuration: uses HGSMI buffer helpers, VBVA request structs/IDs, and the VBVA channel constant.
- Integration role: lower-level transport used by `vbox_mode.c` and `vbox_irq.c` to publish modes and consume host hints.
- Risks: `hgsmi_get_mode_hints` trusts host-returned payload sizing relative to caller-provided `screens`; failures collapse to generic `-EIO`.
- Study notes: display-info updates are fire-and-forget; mode-hint query is synchronous and copies returned hint structs out of the HGSMI buffer.
