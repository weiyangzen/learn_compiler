# Research: sources/bpf-next/fs/xfs/scrub/btree.h

Source group: `group-003694-74f3843ffcff`
Grouped report: `Docs/researches/groups/group-003694-74f3843ffcff_research.md`

## `sources/bpf-next/fs/xfs/scrub/btree.h`
- Purpose: public interface and per-walk state for the generic btree scrubber in `btree.c`.
- Key symbols: `xchk_btree_process_error`, `xchk_btree_xref_process_error`, `xchk_btree_set_corrupt`, `xchk_btree_xref_set_corrupt`, `xchk_btree_set_preen`, and `xchk_btree`.
- Core types: `xchk_btree_rec_fn` is the leaf-record callback; `struct xchk_btree` stores caller context (`sc`, `cur`, `scrub_rec`, `oinfo`, `private`) plus incremental ordering state (`lastrec`, `lastkey[]`) and deferred owner checks.
- Configuration detail: `lastkey[]` is a flexible array sized by `xchk_btree_sizeof(nlevels)`, with `nlevels - 1` entries because leaf records use `lastrec` instead.
- Dependencies: requires XFS btree cursor/record/key unions, `struct xfs_owner_info`, and Linux list support through members used by `btree.c`.
- Integration role: any scrubber that wants generic btree walking includes this header, allocates no state itself, and passes a callback plus opaque `private` pointer.
- Risks/study notes: `xchk_btree_sizeof` guards callers against stack overuse by encouraging heap allocation; callers must pass a sane `bc_nlevels` because the implementation trusts it for sizing.
