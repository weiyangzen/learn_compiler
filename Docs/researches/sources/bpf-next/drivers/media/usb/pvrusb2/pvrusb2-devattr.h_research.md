# Research: sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-devattr.h

Source group: `group-002265-829c31fbadc4`
Grouped report: `Docs/researches/groups/group-002265-829c31fbadc4_research.md`

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-devattr.h`
**Purpose:** Shared schema for pvrusb2 device descriptors and scheme enums. **Key symbols/config:** `struct pvr2_device_desc`, `struct pvr2_device_client_desc`, routing/digital/LED/IR scheme enums, `pvr2_device_table[]` declaration. **Deps/integration:** ties probe-time USB IDs to per-board behavior used by audio/video routing, firmware loading, DVB attach, and feature exposure. **Risks:** many packed flags encode important behavior; callers must interpret enums consistently across files. **Study notes:** read alongside `pvrusb2-devattr.c` to understand the device matrix.
