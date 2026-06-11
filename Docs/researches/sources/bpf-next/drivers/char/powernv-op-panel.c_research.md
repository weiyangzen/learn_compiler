# Research: sources/bpf-next/drivers/char/powernv-op-panel.c

Source group: `group-001087-40325d1869c8`
Grouped report: `Docs/researches/groups/group-001087-40325d1869c8_research.md`

## `sources/bpf-next/drivers/char/powernv-op-panel.c`
- Purpose: misc-device driver for IBM PowerNV operator-panel LCD, mapping writes to OPAL firmware calls.
- Important symbols: global panel geometry/data (`num_lines`, `oppanel_size`, `oppanel_lines`, `oppanel_data`); `__op_panel_update_display()` performs async OPAL write with token management; `oppanel_write()` updates the backing buffer then pushes it to firmware; exclusive access via `oppanel_mutex`.
- Dependencies/configuration: device-tree properties `#length` and `#lines`; OPAL async APIs and `oppanel_line_t`; platform-driver match `"ibm,opal-oppanel"`.
- Integration role: creates `/dev/op_panel` as a single-writer display endpoint; probe allocates the display buffer, constructs OPAL line descriptors with physical addresses, then misc-registers the device.
- Risks/study notes: write failures roll back file position but not buffer contents; buffer physical addresses are handed to firmware, so lifetime and allocation correctness matter; open uses `mutex_trylock`, making the device strictly single-client.
