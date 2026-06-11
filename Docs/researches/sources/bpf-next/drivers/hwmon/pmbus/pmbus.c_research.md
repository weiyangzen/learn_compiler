# Research: sources/bpf-next/drivers/hwmon/pmbus/pmbus.c

Source group: `group-001895-546a1a2f191c`
Grouped report: `Docs/researches/groups/group-001895-546a1a2f191c_research.md`

## `sources/bpf-next/drivers/hwmon/pmbus/pmbus.c`
- Purpose: Generic fallback PMBus driver that discovers capabilities dynamically for devices without dedicated chip drivers.
- Important symbols/config: `struct pmbus_device_info` carries preset page count and flags; `pmbus_identify()` infers page count, VOUT format, and supported sensor groups; the `pmbus_id[]` table encodes per-device flags like `PMBUS_SKIP_STATUS_CHECK`.
- Dependencies/integration: Works entirely through PMBus core helper probes (`pmbus_check_*`, `pmbus_clear_faults`, `pmbus_do_probe`). It intentionally aborts on direct-mode VOUT because generic coefficient handling is not implemented here.
- Risks/study notes: The direct-mode rejection is explicit and important; generic support is intentionally conservative. Dynamic page probing repeatedly writes `PMBUS_PAGE`, so devices with unusual paging side effects may still need dedicated drivers.
