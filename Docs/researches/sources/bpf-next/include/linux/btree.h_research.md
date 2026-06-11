# Research: sources/bpf-next/include/linux/btree.h

Source group: `group-003747-57281c885a10`
Grouped report: `Docs/researches/groups/group-003747-57281c885a10_research.md`

## `sources/bpf-next/include/linux/btree.h`
Purpose: public generic B+tree interface plus typed specializations for native-long, 32-bit, 64-bit, and included 128-bit keys. Key pieces are `struct btree_head`, generic allocation/init/CRUD/merge/iteration prototypes, then macro-instantiated typed APIs through repeated inclusion of `btree-type.h`. Dependencies are `linux/kernel.h`, `linux/mempool.h`, and the geometry objects `btree_geo32/64/128`; integration role is the common in-kernel ordered map abstraction. Risk/study notes: merge is documented as partial-on-failure and BUGs on duplicate keys, so callers must treat it as non-transactional.
