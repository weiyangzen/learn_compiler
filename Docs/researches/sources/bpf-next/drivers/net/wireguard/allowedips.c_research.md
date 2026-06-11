# Research: sources/bpf-next/drivers/net/wireguard/allowedips.c

Source group: `group-002718-08ad87ae22e5`
Grouped report: `Docs/researches/groups/group-002718-08ad87ae22e5_research.md`

## `sources/bpf-next/drivers/net/wireguard/allowedips.c`
- Purpose: RCU-protected prefix trie for WireGuard AllowedIPs lookups and updates for both IPv4 and IPv6.
- Important symbols/config: `struct allowedips_node` storage comes from `node_cache`; `swap_endian()` converts network byte order into the trie’s lookup-friendly representation; `find_node()` performs longest-prefix match; `add()` and `remove_node()` mutate the trie under an external mutex while readers use RCU; `wg_allowedips_lookup_{src,dst}()` return strong peer refs.
- Dependencies: `allowedips.h`, peer refcount helpers, RCU, slab cache, IPv4/IPv6 header helpers.
- Integration role: core routing/authorization structure mapping IP prefixes to peers, used on both ingress and egress packet path.
- Risks/study notes: mutation relies on packed parent-pointer low bits (`parent_bit_packed`) and on `struct allowedips` being 4-byte aligned even on m68k. Endianness handling is nontrivial and essential for correct trie ordering. The design supports exact replacement of peer ownership on duplicate CIDR insertion.
