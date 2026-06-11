# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/coredump.c

Source group: `group-002838-130df36fd793`
Grouped report: `Docs/researches/groups/group-002838-130df36fd793_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/coredump.c`
Purpose: firmware crash snapshot collection and submission through Linux `devcoredump`.

Important symbols/configuration: module param `coredump_memdump`; per-chip memory layouts in `mt7915_mem_regions`, `mt7916_mem_regions`, `mt798x_mem_regions`; `mt7915_coredump_get_mem_layout()` and `_get_mem_size()` size the optional memory dump; `mt7915_coredump_new()` stamps GUID and timestamp under `dump_mutex`; `mt7915_coredump_fw_state/trace/stack/task/context()` read firmware debug registers into a packed text/binary report; `mt7915_coredump_build()` assembles the final `mt7915_coredump` buffer, optionally appending captured memory.

Dependencies: Linux devcoredump/vmalloc/GUID/time APIs, register helpers, and structures declared in `coredump.h`.

Integration role: paired with `mac.c` crash handling; `dump_work` populates `crash_data->memdump_buf`, then this file packages and publishes it.

Risks: large memory dumps are only optional but can be substantial; register interpretation differs between 7915 and 7916/798x; `mt7915_coredump_register()` leaks `crash_data` if `memdump_buf_len==0`? no, that is intentional ownership, but reviewers should watch early-return branches around optional memory allocation.

Study notes: the collected report is mostly a compact introspection format rather than a raw full-core image unless `coredump_memdump=1`.
