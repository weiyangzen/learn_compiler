# Research: sources/bpf-next/fs/xfs/scrub/scrub.h

Source group: `group-003698-f1dec44936f8`
Grouped report: `Docs/researches/groups/group-003698-f1dec44936f8_research.md`

## `sources/bpf-next/fs/xfs/scrub/scrub.h`
- Purpose: shared internal contract for scrub/repair state, operation descriptors, feature flags, relaxation logic, and core prototypes.
- Important symbols: `struct xfs_scrub` is the central context; `struct xchk_meta_ops` defines setup/scrub/repair hooks; `xchk_maybe_relax` and `xchk_should_terminate` implement amortized yielding and fatal-signal exit; `XCHK_*` / `XREP_*` flags partition low bits for scrub state and top bits for repair state.
- Dependencies: many core XFS types plus scheduler/signal primitives used by the inline relax helpers.
- Integration role: almost every file in this subset includes this header; it defines the lifetime model for `sc->buf`, `sc->xfile`, `sc->tempip`, AG/RT cursors, and health masks.
- Risks: `sc->buf` intentionally spans scrub and repair, so ownership mistakes can leak or double-clean; flag misuse can cause hard-to-debug state corruption because both retry behavior and teardown decisions key off these bits.
- Study notes: `CONFIG_XFS_RT` and `CONFIG_XFS_QUOTA` stub out scrubber entrypoints to `xchk_nothing`, which keeps call sites simple and moves feature gating into this header.
