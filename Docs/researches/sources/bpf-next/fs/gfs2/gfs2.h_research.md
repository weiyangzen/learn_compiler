# Research: sources/bpf-next/fs/gfs2/gfs2.h

Source group: `group-003588-c33c1f08bc69`
Grouped report: `Docs/researches/groups/group-003588-c33c1f08bc69_research.md`

## `sources/bpf-next/fs/gfs2/gfs2.h`
- Purpose: tiny common header for basic GFS2-wide constants used across the subsystem.
- Important symbols: `NO_CREATE` / `CREATE`, `NO_FORCE` / `FORCE`, and `GFS2_FAST_NAME_SIZE`.
- Dependencies: none beyond ordinary inclusion; this header is used as a lightweight shared definition point.
- Integration role: `CREATE` is used by glock/inode code when deciding whether lookups may instantiate missing objects. `GFS2_FAST_NAME_SIZE` looks like a compact-name threshold constant, though no use is visible in the provided subset.
- Risks: minimal; the main concern is semantic drift if callers assume different boolean/enum meanings.
- Study notes: this header is intentionally small, so most real subsystem contracts live in `incore.h`, `glock.h`, and `inode.h`.
