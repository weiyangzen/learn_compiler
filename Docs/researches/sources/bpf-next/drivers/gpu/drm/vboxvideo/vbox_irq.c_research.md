# Research: sources/bpf-next/drivers/gpu/drm/vboxvideo/vbox_irq.c

Source group: `group-001818-7021af5fd27a`
Grouped report: `Docs/researches/groups/group-001818-7021af5fd27a_research.md`

## `sources/bpf-next/drivers/gpu/drm/vboxvideo/vbox_irq.c`
- Purpose: host-flag IRQ handling and hotplug/mode-hint update workflow.
- Important symbols: `vbox_irq_handler`, `vbox_update_mode_hints`, `validate_or_set_position_hints`, `vbox_hotplug_worker`, `vbox_irq_init/fini`, `vbox_report_hotplug`.
- Dependencies/configuration: reads host flags from guest heap using `HOST_FLAGS_OFFSET`; uses HGSMI mode-hint and display-info helpers; interacts with DRM connector iteration and hotplug event helpers.
- Integration role: receives host notifications, refreshes cached mode hints and connector state, and raises DRM hotplug events.
- Risks: code explicitly works around a historical host bug where hotplug/cursor capability flags are never cleared; hint validation masks width/height with `0x8fff`, a detail worth tracing to host ABI semantics.
- Study notes: mode hints are pulled under `connection_mutex`; when connector disconnected state changes, the driver proactively sends `VBVA_INFO_SCREEN` back to the host.
