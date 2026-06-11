# Research: sources/bpf-next/fs/xfs/scrub/scrub.c

Source group: `group-003698-f1dec44936f8`
Grouped report: `Docs/researches/groups/group-003698-f1dec44936f8_research.md`

## `sources/bpf-next/fs/xfs/scrub/scrub.c`
- Purpose: main online scrub/repair dispatcher, ioctl entrypoint, retry loop, and teardown path.
- Important symbols: `meta_scrub_ops[]` is the central type-to-handler table; `xchk_validate_inputs` enforces ioctl semantics and feature gating; `xfs_scrub_metadata` runs setup, scrub, optional repair, retry-on-`-EDEADLOCK` / `-ECHRNG`, health updates, stats, and teardown; `xfs_ioc_scrub_metadata` and `xfs_ioc_scrubv_metadata` are the user-facing ioctl paths.
- Dependencies: nearly every scrub subsystem, especially `repair.h`, `health.h`, `stats.h`, `tempfile.h`, `orphanage.h`, tracepoints, and mount/inode/transaction helpers.
- Integration role: this is the subsystem front door. Every scrub type ultimately passes through this file’s validation, transaction ownership, retry behavior, and result flag handling.
- Risks: the retry logic preserves state flags across retries, so new handlers must be careful about side effects before returning `-EDEADLOCK` or `-ECHRNG`; vectored scrub barrier semantics depend on earlier vector return codes and output flags; repair support is deferred until corruption is confirmed, which is correct but easy to misread during debugging.
- Study notes: `-EFSCORRUPTED` / `-EFSBADCRC` are translated into `XFS_SCRUB_OFLAG_CORRUPT` with a successful ioctl return, which is a key user/kernel contract here; RTGROUP validation contains a compatibility shim for older userspace that still passes `sm_agno == 0`.
