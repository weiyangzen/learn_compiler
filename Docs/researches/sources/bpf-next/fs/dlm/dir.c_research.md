# Research: sources/bpf-next/fs/dlm/dir.c

Source group: `group-003560-5ce17c3cb1c8`
Grouped report: `Docs/researches/groups/group-003560-5ce17c3cb1c8_research.md`

## `sources/bpf-next/fs/dlm/dir.c`
- Purpose: owns directory-node mapping and directory recovery, i.e. deciding which node tracks the master of each resource and reconstructing that mapping after failures.
- Important symbols: `dlm_hash2nodeid()` maps a resource hash to a node using upper 16 bits and `ls_total_weight`; `dlm_recover_directory()` pulls remote master-name lists with `dlm_rcom_names()` and reconciles them through `dlm_master_lookup()`; `dlm_copy_master_names()` streams locally mastered resource names back to another node during directory recovery.
- Data structures: `struct dlm_dir_dump` tracks multi-message directory dumps per requesting node, including initial recovery sequence and the last emitted `res_masters_list` position.
- Dependencies: depends on lockspace membership (`ls_nodes`, `ls_node_array`, `ls_total_weight`), resource lookup (`dlm_search_rsb_tree()`), remote recovery messaging (`dlm_rcom_names()`), and master reconciliation (`dlm_master_lookup()`).
- Integration role: bridges steady-state hashing with recovery-time reconstruction. `lock.c` computes `res_dir_nodeid` from the same hash path and later depends on directory replies to validate or repair `res_master_nodeid`.
- Risks: correctness depends on `ls_masters_list` stability plus `ls_recover_seq`; the code sanity-checks both and drops/restarts per-node dump context on mismatch, which suggests stale or overlapping dumps are a known hazard. `find_rsb_root()` falls back from rsbtbl to `ls_masters_list`, so callers must tolerate resources not currently hashed but still tracked for recovery.
- Study notes: the wire format for name dumps is explicit here: repeated `__be16 namelen + name`, `0x0000` for end-of-buffer, `0xFFFF` for end-of-dump.
