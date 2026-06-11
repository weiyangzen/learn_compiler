# Research: sources/bpf-next/sound/soc/sdca/sdca_hid.c

Source group: `group-004383-4db0184d1be9`
Grouped report: `Docs/researches/groups/group-004383-4db0184d1be9_research.md`

## `sources/bpf-next/sound/soc/sdca/sdca_hid.c`
- Purpose: Minimal HID transport glue for SDCA HIDE entities, allowing HID descriptors from DisCo to surface as Linux HID devices and input reports.
- Key symbols: `sdca_add_hid_device()` allocates and registers a `hid_device` on `BUS_SDW`; `sdca_hid_process_report()` claims UMP ownership, reads the HIDTX message, returns ownership to device, and injects the report with `hid_input_report()`.
- Dependencies/integration: relies on parsed HID descriptors/report descriptors in `entity->hide`, UMP helpers for transport, and IRQ dispatch from `sdca_interrupts.c`.
- Risks/study notes: `raw_request` GET/SET report support is stubbed out, so only input-report style usage is implemented here; bad report descriptor size is rejected before HID registration/parsing.
