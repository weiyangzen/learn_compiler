# Research: sources/bpf-next/fs/jfs/jfs_txnmgr.h

Source group: `group-003601-cc06c8268c6f`
Grouped report: `Docs/researches/groups/group-003601-cc06c8268c6f_research.md`

## `sources/bpf-next/fs/jfs/jfs_txnmgr.h`
- Purpose: defines in-memory transaction, lock, line-lock, xtree-lock, and map-lock structures plus commit/type/state flags.
- Important symbols/configuration: `struct tblock` carries shared logsync prefix, lock chain, log identity, group-commit state, and delete/create payload union; `struct tlock` overlays its `lock[24]` region with `linelock`, `xtlock`, `maplock`, or `xdlistlock`; commit flags `COMMIT_*` and tlock type/flag bits drive most branches in `jfs_txnmgr.c`.
- Dependencies/integration: imports `jfs_logmgr.h`; `tid_to_tblock()` and `lid_to_tlock()` expose global tables; overlay structures are consumed directly by logging code (`lmWriteRecord`) and allocation-map update code.
- Risks/study notes: many comments warn that sizes/alignment must not change, especially because `tid_t`/`lid_t` are 16-bit and the lock overlays assume exact packing; best read alongside `xtLog()` and `txUpdateMap()` to see how each overlay variant is interpreted.
