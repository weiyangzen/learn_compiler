# Research: sources/bpf-next/drivers/net/wireguard/allowedips.h

Source group: `group-002718-08ad87ae22e5`
Grouped report: `Docs/researches/groups/group-002718-08ad87ae22e5_research.md`

## `sources/bpf-next/drivers/net/wireguard/allowedips.h`
- Purpose: public interface and layout definitions for the AllowedIPs trie.
- Important symbols/config: `struct allowedips_node` stores peer pointer, two child pointers, precomputed bit offsets, key bytes, and either `peer_list` linkage or RCU head; `struct allowedips` keeps separate IPv4/IPv6 roots and a mutation sequence counter.
- Dependencies: Linux IP/IPv6 types, mutexes, and `struct wg_peer`.
- Integration role: shared contract for AllowedIPs operations used by the rest of WireGuard.
- Risks/study notes: the alignment comment on `struct allowedips` is important: the implementation steals low pointer bits for metadata. Callers must provide the external mutex for all mutating operations.
