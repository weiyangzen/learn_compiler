# Research: sources/bpf-next/drivers/net/wireless/marvell/libertas/firmware.c

Source group: `group-002824-759851a63809`
Grouped report: `Docs/researches/groups/group-002824-759851a63809_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/firmware.c`
- Purpose: synchronous and asynchronous firmware lookup/loading for Libertas, including helper+main two-stage firmware pairs selected from a model-filtered table.
- Important symbols: `lbs_get_firmware_async`, `lbs_get_firmware`, `lbs_wait_for_firmware_load`, internal callbacks `helper_firmware_cb`, `main_firmware_cb`, `load_next_firmware_from_table`.
- Dependencies: Linux firmware loader, `struct lbs_fw_table`, callback/waitqueue state in `struct lbs_private`.
- Integration role: abstracts firmware filename selection and staged loading away from bus-specific code.
- Risks: async path stores callback and table iteration state in `lbs_private`; callers must respect `fw_waitq`/`fw_callback` lifetime rules. Main callback releases firmware objects after notifying caller, so caller must not assume ownership beyond callback semantics shown here.
- Study notes: table iteration falls through to the next matching entry on missing firmware, allowing fallback firmware naming schemes per card model.
