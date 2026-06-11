# Research: sources/bpf-next/fs/xfs/scrub/common.c

Source group: `group-003694-74f3843ffcff`
Grouped report: `Docs/researches/groups/group-003694-74f3843ffcff_research.md`

## `sources/bpf-next/fs/xfs/scrub/common.c`
- Purpose: shared scrub infrastructure for error handling, outcome flagging, AG/rtgroup setup, transaction setup, inode acquisition, xref gating, metadata buffer re-verification, and several helper queries.
- Error model: `__xchk_process_error` and `__xchk_fblock_process_error` convert verifier/media errors into scrub flags and traces, while preserving runtime failures like `ENOMEM`; `ECANCELED` is treated as “stop early, but do not return error”.
- Outcome helpers: `xchk_*_set_corrupt`, `_xref_set_corrupt`, `_set_preen`, `_set_warning`, and `xchk_set_incomplete` centralize scrub result flagging and tracing.
- AG/rtgroup lifecycle: `xchk_ag_read_headers`, `xchk_perag_drain_and_lock`, `xchk_ag_btcur_init/free`, `xchk_rtgroup_init/lock/free` coordinate header buffers, btree cursors, and intent-drain synchronization needed for consistent cross-references.
- Inode handling: `xchk_iget_for_scrubbing`, `xchk_iget_agi`, `xchk_install_*_inode`, `xchk_setup_inode_contents`, and `xchk_irele` carefully avoid deadlocks with inode allocation/reclaim and transaction constraints.
- Cross-reference control: `xchk_should_check_xref` disables further xref work after corruption or xref failure and tears down broken xref cursors instead of aborting the main scrub.
- Integration role: nearly every scrubber depends on this file for setup/teardown policy, consistent error semantics, and safe lock/transaction patterns.
- Risks: this file encodes many subtle concurrency contracts, especially around AG intent draining, inode cache races, and dropping `I_DONTCACHE` on release during transactions; misuse of these helpers can turn scrub into a deadlock source.
- Study notes: the realtime support mirrors AG logic but is conditionally compiled under `CONFIG_XFS_RT`; `xchk_metadata_inode_forks` shows how higher-level scrubbers compose sub-scrubs and extra invariants for metadata inodes.
