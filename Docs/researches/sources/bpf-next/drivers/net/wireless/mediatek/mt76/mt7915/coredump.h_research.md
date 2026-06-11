# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/coredump.h

Source group: `group-002838-130df36fd793`
Grouped report: `Docs/researches/groups/group-002838-130df36fd793_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/coredump.h`
Purpose: shared crash-dump ABI for mt7915 devcoredump support, with config-dependent stubs.

Important symbols/configuration: packed export structures `mt7915_coredump`, `mt7915_coredump_mem`, `mt7915_mem_hdr`, and `mt7915_mem_region`; API surface `mt7915_coredump_get_mem_layout/new/submit/register/unregister`; `#ifdef CONFIG_DEV_COREDUMP` provides real declarations, else inline stubs.

Dependencies: `mt7915.h` for device types and `ETHTOOL_FWVERS_LEN`, kernel GUID packing, and compile-time config.

Integration role: defines the report layout consumed by `coredump.c` and the stubbed interface used by the rest of the driver.

Risks: structure packing and flexible arrays are part of the dump format; any field reorder/change would affect userspace parsers of generated coredumps.

Study notes: the string fields (`magic`, `fw_state`, trace labels) make the binary intentionally partly self-describing.
