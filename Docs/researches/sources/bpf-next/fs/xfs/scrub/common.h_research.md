# Research: sources/bpf-next/fs/xfs/scrub/common.h

Source group: `group-003694-74f3843ffcff`
Grouped report: `Docs/researches/groups/group-003694-74f3843ffcff_research.md`

## `sources/bpf-next/fs/xfs/scrub/common.h`
- Purpose: declarations and inline policy helpers for the shared scrub infrastructure implemented in `common.c`.
- Important APIs: transaction setup/cancel, generic and file-block error processing, AG/rtgroup setup, inode setup/locking, xref gating, buffer recheck, inode counting, and metadata-fork helpers.
- Compile-time configuration: many helpers are conditionally exposed or stubbed under `CONFIG_XFS_RT` and `CONFIG_XFS_QUOTA`, which keeps scrub call sites simple while making unsupported paths fail cleanly.
- Important inline policies: `xchk_setup_nothing`, `xchk_ag_init_existing`, `xchk_iget_safe`, `xchk_skip_xref`, `xchk_needs_repair`, `xchk_could_repair`, and `xchk_need_intent_drain`.
- Dependencies: ties scrub code to `struct xfs_scrub`, AG/rtgroup context structs, cursor types, scrub metadata flags, and repair-side flags such as `XREP_ALREADY_FIXED`.
- Integration role: this header is the contract layer used across the scrub and repair subtree; it defines the canonical way to acquire state before touching AGs, inodes, or realtime metadata.
- Risks/study notes: callers should understand the difference between “cannot scrub here” stubs like `xchk_setup_nothing` and real corruption; `xchk_skip_xref` means later cross-reference checks silently disappear once corruption is already known.
