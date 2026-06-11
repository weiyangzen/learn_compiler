# Research: sources/bpf-next/drivers/misc/genwqe/card_debugfs.c

Source group: `group-002304-ef2de321089c`
Grouped report: `Docs/researches/groups/group-002304-ef2de321089c_research.md`

## `sources/bpf-next/drivers/misc/genwqe/card_debugfs.c`
- Purpose: debugfs surface for live and saved FFDC/register dumps, queue state, timers, VF configuration, and driver/card metadata.
- Important symbols/configuration: `curr_dbg_uidn_show()`/`prev_dbg_uidn_show()` expose FFDC buffers; `curr_regs_show()`/`prev_regs_show()` dump FIR/FEC-style registers; `ddcb_info_show()` prints queue stats, queue MMIO registers, and per-DDCB summary; `genwqe_init_debugfs()` creates PF-only vs VF-visible nodes.
- Dependencies/integration: depends on FFDC helpers from `card_utils.c`, queue/register state from `struct genwqe_dev` and `struct ddcb_queue`, and Linux `seq_file`/`debugfs`. It is observational only but valuable for diagnosing failures found in `card_ddcb.c`.
- Risks/study notes: debugfs output reads live registers and queue memory without deep synchronization, so snapshots may be inconsistent under load; `curr_regs_show()` allocates but never frees `regs`, which looks like a leak in the read handler.
