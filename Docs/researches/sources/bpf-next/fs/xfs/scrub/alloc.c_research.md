# Research: sources/bpf-next/fs/xfs/scrub/alloc.c

Source group: `group-003693-60bb3fdb445b`
Grouped report: `Docs/researches/groups/group-003693-60bb3fdb445b_research.md`

## `sources/bpf-next/fs/xfs/scrub/alloc.c`

Purpose: Scrubs AG free-space btrees (`bnobt` and `cntbt`) and provides a shared xref helper for checking that space is allocated, not free.

Important symbols/configuration:
- `xchk_setup_ag_allocbt` sets drain gates, initializes AG btree scrub state, and invokes repair setup if repair is possible.
- `xchk_allocbt_rec` validates each freespace record via `xfs_alloc_check_irec`, mergeability checks, and cross-references.
- `xchk_allocbt_xref_other` ensures each bnobt record has a matching cntbt record, and vice versa.
- `xchk_allocbt_mergeable` flags adjacent mergeable records as corruption, since freespace records should be coalesced.
- `xchk_xref_is_used_space` is a reusable helper that rejects metadata/data extents overlapping freespace records.

Dependencies/integration:
- Uses generic scrub btree walker `xchk_btree`.
- Consumes cursors from `sc->sa.bno_cur` and `sc->sa.cnt_cur`.
- Cross-references with inode chunks, ownership, shared extents, and CoW staging via helpers from other scrub modules.

Risks:
- Cross-reference logic depends on `sm_type`; wrong scrub type would compare against the wrong sibling tree.
- Mergeability check assumes adjacent extents under `uint32_t` length limits should already have been merged.
- `xchk_xref_is_used_space` silently skips if the bnobt cursor is absent or xrefs are disabled.

Study notes:
- This file is a compact example of scrub-record validation: decode on-disk record, validate local invariants, then xref against peers.
- `xchk_xref_is_used_space` is used elsewhere for AG header and mapping validation.
