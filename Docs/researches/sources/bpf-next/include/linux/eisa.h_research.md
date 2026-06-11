# Research: sources/bpf-next/include/linux/eisa.h

Source group: `group-003755-b76eda84cea8`
Grouped report: `Docs/researches/groups/group-003755-b76eda84cea8_research.md`

## `sources/bpf-next/include/linux/eisa.h`
Core EISA bus header. It defines bus constants/register offsets, `struct eisa_device`, `struct eisa_driver`, `struct eisa_root_device`, helper casts, `eisa_get_region_index()`, and registration entry points guarded by `CONFIG_EISA`. Dependencies span generic device model, resources, and modalias matching (`struct eisa_device_id`). Integration is the classic Linux bus model: root registration creates the bus, drivers bind via `id_table`, and per-device private data uses `eisa_{get,set}_drvdata()`. Risks include the legacy hardware assumptions (`EISA_MAX_SLOTS`, resource indexing), the odd `eisa_get_region_index()` bit extraction, and stubbed-out behavior when `CONFIG_EISA` is off.
