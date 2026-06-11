# Research: sources/bpf-next/fs/ubifs/master.c

Source group: `group-003677-407f82441c48`
Grouped report: `Docs/researches/groups/group-003677-407f82441c48_research.md`

## `sources/bpf-next/fs/ubifs/master.c`
- Purpose: reads, validates, authenticates, recovers, and writes the duplicated UBIFS master node that anchors log, index, LPT, and space-accounting state.
- Important symbols: `scan_for_master()` scans both master LEBs and picks the latest matching node; `validate_master()` sanity-checks decoded fields against geometry and accounting constraints; `ubifs_read_master()` loads fields into `ubifs_info`; `ubifs_write_master()` writes both copies at the same offset; `ubifs_compare_master_node()` intentionally ignores the common header and embedded HMAC region.
- Dependencies: uses scan/recovery helpers, authentication helpers (`mst_node_check_hash()`, `ubifs_node_verify_hmac()`), and many geometry values computed elsewhere (`nnode_sz`, `ltab_sz`, `lsave_sz`, LPT bounds, log bounds).
- Integration role: this file is the mount-time source of truth for current root index position, log head, LPT root/head, orphan/LPT pointers, commit number, and global space counters.
- Risks: master validation is broad but manual, so missing a bound or alignment rule would expose corrupted state; dual-copy comparison/authentication must tolerate differing sequence numbers but reject semantic divergence; resize handling mutates counters in memory before the next RW writeback.
- Study notes: authenticated images may verify via master hash if the HMAC field is zero; `ubifs_write_master()` advances within the master LEB until full, then unmaps and restarts at offset 0.
