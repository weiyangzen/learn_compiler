# Research: sources/bpf-next/drivers/media/pci/mantis/mantis_pcmcia.c

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mantis/mantis_pcmcia.c`
- **Purpose/integration:** CAM presence/jitter handling for the PCMCIA slot. `mantis_event_cam_plugin()` / `_unplug()` switch GPIF interrupt masks between plug-in/plug-out detection and update `slot_state`; `mantis_pcmcia_init()` detects initial presence and reports EN50221 CAM status.
- **Risks/study notes:** The code assumes jitter manifests as repeated same-state events and suppresses them via `slot_state`. Plug/unplug/reset magic values and GPIF mask toggling are tightly hardware-specific.
