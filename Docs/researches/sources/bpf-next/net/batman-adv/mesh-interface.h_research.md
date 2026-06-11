# Research: sources/bpf-next/net/batman-adv/mesh-interface.h

Source group: `group-004028-e0d4d96debae`
Grouped report: `Docs/researches/groups/group-004028-e0d4d96debae_research.md`

## `sources/bpf-next/net/batman-adv/mesh-interface.h`
- Purpose: public interface for mesh-interface support.
- Important symbols: declares `batadv_skb_head_push()`, `batadv_interface_rx()`, `batadv_meshif_is_valid()`, `batadv_meshif_create_vlan()`, `batadv_meshif_vlan_get()`, and exported `batadv_link_ops`.
- Lifetime API: `batadv_meshif_vlan_put()` is the inline refcount drop helper paired with `batadv_meshif_vlan_release()`.
- Dependencies: depends on `main.h` types like `batadv_priv`, `batadv_meshif_vlan`, and `batadv_orig_node`; also kernel `kref`, `netdevice`, and `skbuff`.
- Integration role: this header is the contract consumed by netlink, RX handling, and mesh/VLAN management elsewhere.
- Risks/study notes: only the `put()` helper is inline here; all concurrency and object semantics live in the `.c`, so read both together when tracing VLAN lifetime.
