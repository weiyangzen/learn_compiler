# Research: sources/bpf-next/drivers/reset/reset-ti-sci.c

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/reset-ti-sci.c`
- Purpose: TI SCI-backed reset controller translating Linux reset requests into TI system-controller reset state reads/modifies/writes.
- Key symbols: `ti_sci_reset_control` stores `(dev_id, reset_mask)` per consumer-derived reset; `ti_sci_reset_of_xlate()` allocates one control object per phandle args pair and stores it in an `idr`; `ti_sci_reset_set()` performs serialized RMW via TI SCI ops.
- Dependencies/integration: requires DT consumers to specify two reset cells `(device-id, bitmask)`; uses `devm_ti_sci_get_handle()`, persistent `idr`, and non-devm `reset_controller_register()/unregister()`.
- Risks/study notes: `of_xlate` allocates new control objects each time a spec is translated, so repeated lookups could create multiple IDs for the same underlying reset tuple; there is no deduplication.
