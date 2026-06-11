# Research: sources/bpf-next/drivers/crypto/hisilicon/debugfs.c

Source group: `group-001234-f2f631e2896f`
Grouped report: `Docs/researches/groups/group-001234-f2f631e2896f_research.md`

## `sources/bpf-next/drivers/crypto/hisilicon/debugfs.c`
- Purpose: shared debugfs support for HiSilicon QM-based accelerators. It provides register dumps, queue/context dump commands, usage/state views, diff-reg tracking, and per-device debug knobs.
- Important symbols/config:
  - Debug commands are table-driven via `qm_cmd_dump_table` and written to `qm/cmd`.
  - `qm_dfx_regs`, `qm_vf_dfx_regs`, and `qm_diff_regs` define the register views/snapshots.
  - Exported helpers: `hisi_qm_regs_dump()`, `hisi_qm_regs_debugfs_init()`, `hisi_qm_regs_debugfs_uninit()`, `hisi_qm_acc_diff_regs_dump()`, `hisi_qm_debug_init()`, `hisi_qm_debug_regs_clear()`.
  - Per-file controls include `current_qm`, `current_q`, `clear_enable`, `status`, `regs`, `cmd`, `diff_regs`, `dev_usage`, `qm_state`.
- Dependencies:
  - Relies on `struct hisi_qm`, mailbox/XQC helpers such as `qm_set_and_get_xqc()`, DFX access serialization via `hisi_qm_get_dfx_access()`, and debugfs/seq_file infrastructure.
- Integration role:
  - Common service layer consumed by HPRE and likely SEC/ZIP. HPRE calls `hisi_qm_regs_debugfs_init()` and `hisi_qm_debug_init()` from its own debugfs setup.
  - The command parser can dump SQC/CQC/EQC/AEQC/SQ/CQ/EQ/AEQ structures, which is useful for live queue inspection.
- Risks:
  - Debugfs write paths directly mutate hardware selection registers (`current_qm`, `current_q`, clear-on-read enable), so misuse can perturb diagnostics.
  - Many dumps read live device memory/registers without broader snapshotting; results are inherently race-prone.
  - Command parsing is hand-written with `strsep`/`kstrtou32`; robust enough for debugfs, but easy to extend incorrectly.
- Study notes:
  - `dfx_regs_init()`/`qm_diff_regs_init()` capture baseline register snapshots for later “diff” reporting.
  - `qm_usage_show()` and `qm_state_show()` already handle suspended devices via `-EAGAIN` from DFX access helpers.
