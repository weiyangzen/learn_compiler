# Research: sources/bpf-next/drivers/md/bcache/bset.h

Source group: `group-002073-7dadae4a5a4d`
Grouped report: `Docs/researches/groups/group-002073-7dadae4a5a4d_research.md`

## `sources/bpf-next/drivers/md/bcache/bset.h`
- Internal API and design notes for bkeys/bsets/btree-key handling. It defines `struct bset_tree`, `struct btree_keys`, iterator/keylist types, search/sort interfaces, and a large set of inline helpers around key comparison, key slicing, and iteration.
- Key symbols: `struct btree_keys_ops` is the polymorphic hook set used by higher btree logic; iterator helpers (`bch_btree_iter_stack_init()`, `bch_btree_iter_next()`), key mutation helpers (`bch_cut_front()`, `bch_cut_back()`, `preceding_key()`), and stats/sort declarations shape most of the `bset.c` behavior.
- Risks/study notes: the “invalid” vs “bad” pointer distinction is subtle but intentional and affects GC/rewrite behavior; many helpers encode extent ordering assumptions with `BUG_ON`; the comments explain the compressed auxiliary search-tree design and are effectively part of the implementation contract.
