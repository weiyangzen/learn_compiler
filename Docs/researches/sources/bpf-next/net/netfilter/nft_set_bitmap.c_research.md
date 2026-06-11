# Research: sources/bpf-next/net/netfilter/nft_set_bitmap.c

Source group: `group-004114-55e6d469c144`
Grouped report: `Docs/researches/groups/group-004114-55e6d469c144_research.md`

## `sources/bpf-next/net/netfilter/nft_set_bitmap.c`
- Purpose: bitmap-backed nftables set implementation optimized for tiny key spaces, using two generation bits per logical element plus a linked list of real elements.
- Important symbols: `struct nft_bitmap`, `struct nft_bitmap_elem`, `nft_bitmap_lookup()`, `insert/remove/activate/deactivate/flush`, `nft_bitmap_size()`, `nft_set_bitmap_type`.
- Dependencies/integration: depends on nft generation masks, set extension keys, commit mutex-aware RCU walks, and fixed key lengths of 1 or 2 bytes.
- Risks: `estimate()` rejects `klen > 2` and sets with element expressions; lookup returns a static dummy `nft_set_ext` instead of per-element metadata, so this backend is for membership tests rather than rich per-element datapath payloads.
- Study notes: the file’s long comment is important: `11`, `00`, `01`, `10` encode current/next generation state transitions, which explains why list state and bitmap bits must be updated together.
