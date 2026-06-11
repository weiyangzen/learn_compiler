# Research: sources/bpf-next/drivers/dma/qcom/hidma_mgmt_sys.c

Source group: `group-001269-05daa71c52b1`
Grouped report: `Docs/researches/groups/group-001269-05daa71c52b1_research.md`

## `sources/bpf-next/drivers/dma/qcom/hidma_mgmt_sys.c`
- Purpose: sysfs layer for reading and modifying HIDMA management parameters globally and per channel.
- Important symbols/configuration: macro-generated get/set accessors for scalar fields; per-channel custom setters for `priority` and `weight`; root attributes plus `chanops/chanN/{priority,weight}` hierarchy.
- Dependencies: sysfs/kobject APIs, management setup API in `hidma_mgmt.h`.
- Integration role: every write path updates the in-memory field, calls `hidma_mgmt_setup()` to reprogram hardware, and rolls back on error; probe-side `hidma_mgmt_init_sys()` constructs the visible control tree.
- Risks: no teardown path is visible for created kobjects/files, so lifecycle relies on device-managed cleanup and kobject parent destruction; attribute dispatch is string-compare based.
- Study notes: writable scalar attributes in `hidma_mgmt_files[]` are currently all exported read-only (`S_IRUGO`), while per-channel `priority`/`weight` are writable.
