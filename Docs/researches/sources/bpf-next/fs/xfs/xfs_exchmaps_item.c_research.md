# Research: sources/bpf-next/fs/xfs/xfs_exchmaps_item.c

Source group: `group-003700-687386533504`
Grouped report: `Docs/researches/groups/group-003700-687386533504_research.md`

## `sources/bpf-next/fs/xfs/xfs_exchmaps_item.c`
- Purpose: implements deferred log intent/done items for exchanging file mappings between two inodes, including creation, relogging, recovery, and completion.
- Important symbols: XMI/XMD lifecycle (`xfs_xmi_init`, `xfs_xmi_release`, `xfs_exchmaps_create_intent`, `xfs_exchmaps_create_done`, `xfs_exchmaps_finish_item`, `xfs_exchmaps_relog_intent`), and recovery handlers (`xlog_recover_xmi_commit_pass2`, `xlog_recover_xmd_commit_pass2`, `xfs_exchmaps_recover_work`).
- Dependencies/configuration: built atop the generic deferred-op framework, AIL/log recovery plumbing, inode handle recovery, and exchange-range helpers (`xfs_exchmaps_finish_one`, `xfs_exchmaps_estimate`, `xfs_exchmaps_ensure_reflink`, `xfs_exchmaps_upgrade_extent_counts`).
- Integration role: XMI logs the long-running intent; XMD records completion and releases the matched intent by id. Recovery reconstructs an in-core deferred intent from the logged format and resumes the multi-transaction exchange.
- Risks: reference counting is delicate because XMI can be released from both log-item lifecycle and XMD processing. Recovery validity checks are narrow but critical: inode numbers, generations, startoffs, blockcount, and flags must all remain sane.
