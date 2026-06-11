# Research: sources/bpf-next/fs/jffs2/debug.c

Source group: `group-003597-4674ec960ab9`
Grouped report: `Docs/researches/groups/group-003597-4674ec960ab9_research.md`

## `sources/bpf-next/fs/jffs2/debug.c`
- Purpose: debug-only integrity checks and dump helpers for block accounting, fragtrees, node refs, raw nodes, and prewrite flash verification.
- Important symbols/config: sanity checks `__jffs2_dbg_acct_sanity_check*`, paranoia checks for fragtrees/accounting/prewrite, dump helpers for block lists/node refs/fragtree/buffers/nodes, and many `BUG()` paths.
- Dependencies: `debug.h` feature macros, CRC32 helpers, `jffs2_flash_read()`, MTD state in `jffs2_sb_info`, and fragtree/node-ref utilities from `nodelist.h`.
- Integration role: support code for diagnosing corruption or violated invariants during mount, GC, erase, and write paths.
- Risks: many checks hard-stop with `BUG()`; dump code is large and lock-sensitive; prewrite check reads back target flash range and can be expensive.
- Study notes: this file encodes many filesystem invariants worth learning first, especially accounting equations and fragtree assumptions around `REF_PRISTINE`.
