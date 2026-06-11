# Research: sources/bpf-next/fs/ubifs/lpt.c

Source group: `group-003677-407f82441c48`
Grouped report: `Docs/researches/groups/group-003677-407f82441c48_research.md`

## `sources/bpf-next/fs/ubifs/lpt.c`
- Purpose: implements the on-flash LEB Properties Tree (LPT), including geometry calculation, node packing/unpacking, default-image creation, lazy loading, lookup, scan, copy-on-write updates, and integrity checking for UBIFS LEB property metadata.
- Important symbols: `do_calc_lpt_geom()` / `ubifs_calc_lpt_geom()` derive bit widths and serialized sizes; `ubifs_pack_*()` / `ubifs_unpack_*()` define the LPT wire format; `ubifs_create_dflt_lpt()` builds an initial tree, `ltab`, and optional `lsave`; `ubifs_lpt_lookup()` and `ubifs_lpt_lookup_dirty()` are the main read/update entry points; `dirty_cow_nnode()` / `dirty_cow_pnode()` implement commit-safe COW semantics.
- Data model: pnodes hold `ubifs_lprops` leaves, nnodes hold child branches, `ltab` tracks free/dirty space inside the LPT area itself, and `lsave` caches selected main-area LEB numbers only in the big-LPT model. `lnum == 0` is a sentinel for unwritten empty subtrees.
- Dependencies: tightly coupled to `struct ubifs_info` geometry fields, category management (`ubifs_add_to_cat()`, `ubifs_replace_cat()`, `ubifs_categorize_lprops()`), flash I/O (`ubifs_leb_read()`, `ubifs_leb_change()`), hash helpers, CRC16, and master-node hash verification.
- Integration role: this is the allocator-facing metadata layer used during mount, lookup, commit preparation, and space accounting; it bridges persistent LPT state and in-memory category heaps/lists.
- Risks: heavy reliance on bit-width math and exact offsets makes off-by-one or alignment bugs dangerous; big/small LPT mode diverges in numbering and persistence behavior; COW state, dirty accounting, and category replacement must remain consistent across commit boundaries; `ltab` must fit in one LEB by design.
- Study notes: pnode `free`/`dirty` values are serialized in 8-byte units (`>> 3` / `<< 3`); nnode/pnode numbering encodes tree position and is later revalidated; `ubifs_lpt_scan_nolock()` can materialize partial paths into memory on demand.
