# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/ruc.c

Source group: `group-001984-8e81be651dfb`
Grouped report: `Docs/researches/groups/group-001984-8e81be651dfb_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/ruc.c`
- Purpose: common RC/UC send/receive utilities. It validates incoming addressing headers (`hfi1_ruc_check_hdr`), builds GRHs (`hfi1_make_grh`), constructs 9B/16B transport headers with optional AHG reuse, and runs the generic send loop (`hfi1_do_send`).
- Important symbols/config: `build_ahg()` manages on-chip header generation reuse for middle packets; `hfi1_make_ruc_header_9B/16B()` insert P_Key, migration/BECN bits, GRH, padding, and AHG mode; `hfi1_schedule_send_yield()` enforces timeslicing; `hfi1_do_send()` selects RC/UC/UD builders and handles loopback fast paths.
- Dependencies: QP address handles and migration state, SDMA engine/AHG APIs, packet/header format helpers, workqueue congestion checks, `get_waiting_verbs_txreq()`, and per-port SL/SC/VL mappings.
- Integration role: `rc.c` relies on this file for the final wire header and for the actual send-engine execution model. AHG optimization is only possible because RC/UC builders signal “middle” packets into these helpers.
- Risks/study notes: AHG is intentionally disabled by GRH, BECN, and non-migrated states; header selection differs between 9B and 16B multicast/global cases; `hfi1_ruc_check_hdr()` is part of path migration correctness and touches `s_lock` only around `hfi1_migrate_qp()`.
