# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/coredump.c

Source group: `group-002842-1daadb194b67`
Grouped report: `Docs/researches/groups/group-002842-1daadb194b67_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/coredump.c`
Purpose: MT7996 firmware crash dump capture and submission, including optional firmware memory dumping.

Important symbols/configuration: module param `coredump_memdump`; static memory-region layout tables; `mt7996_coredump_new()` stamps GUID/timestamp after checking firmware dump state; `mt7996_coredump_build()` assembles metadata, firmware state, PC/LR stacks, and optional memory dump into a `devcoredump` payload; register/unregister allocate and free crash buffers.

Dependencies/integration: uses `devcoredump`, device registers for assert state and stack logs, and struct definitions from `coredump.h`. It is enabled only when compiled with devcoredump support.

Risks/study notes: memory dump size is precomputed from static layouts, so layout correctness is critical. Stack collection temporarily stops/resumes call-stack recording in non-exception mode, which is a subtle firmware interaction.
