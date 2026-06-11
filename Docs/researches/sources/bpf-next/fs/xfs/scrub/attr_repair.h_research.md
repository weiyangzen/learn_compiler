# Research: sources/bpf-next/fs/xfs/scrub/attr_repair.h

Source group: `group-003693-60bb3fdb445b`
Grouped report: `Docs/researches/groups/group-003693-60bb3fdb445b_research.md`

## `sources/bpf-next/fs/xfs/scrub/attr_repair.h`

Purpose: Small interface header for attr-fork repair helpers shared with other scrub/repair code.

Important symbols/configuration:
- Declares `xrep_xattr_swap`, `xrep_xattr_reset_fork`, `xrep_xattr_reset_tempfile_fork`.

Dependencies/integration:
- Depends on `struct xrep_tempexch` and `struct xfs_scrub` from surrounding scrub/repair code.

Risks:
- None in-header; semantics are defined by the repair implementation.

Study notes:
- This header marks the attr repair operations that are reusable outside the main repair entrypoint.
