# Research: sources/bpf-next/drivers/net/ethernet/airoha/airoha_ppe_debugfs.c

Source group: `group-002383-4a9fb90dce08`
Grouped report: `Docs/researches/groups/group-002383-4a9fb90dce08_research.md`

## `sources/bpf-next/drivers/net/ethernet/airoha/airoha_ppe_debugfs.c`
- Debugfs inspection layer for PPE FOE contents, exposing all entries and bound entries in human-readable form.
- Important symbols: `airoha_debugfs_ppe_print_tuple()`, `airoha_ppe_debugfs_foe_show()`, `airoha_ppe_debugfs_foe_all_show()`, `airoha_ppe_debugfs_foe_bind_show()`, and `airoha_ppe_debugfs_init()`.
- Dependencies: `seq_file`, debugfs, PPE entry/type/state layouts from `airoha_eth.h`, and stats retrieval through `airoha_ppe_foe_entry_get_stats()`.
- Integration role: read-only observability aid for the otherwise opaque FOE SRAM/DRAM tables and NPU-backed packet/byte counters.
- Risks/study notes: output reconstructs MAC/IP tuples directly from hardware-formatted entries, so partial/invalid entries may print oddly; it assumes current entry layout variants correctly based on packet type.
