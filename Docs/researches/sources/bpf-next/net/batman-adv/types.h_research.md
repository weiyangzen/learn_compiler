# Research: sources/bpf-next/net/batman-adv/types.h

Source group: `group-004030-bdfc26e042e1`
Grouped report: `Docs/researches/groups/group-004030-bdfc26e042e1_research.md`

## `sources/bpf-next/net/batman-adv/types.h`
- Purpose: Central type/enum/state definition header for batman-adv, including core mesh objects, per-feature private state, and TVLV-related structs.
- Important symbols/configuration: `struct batadv_priv`, `struct batadv_orig_node`, `struct batadv_hard_iface`, `struct batadv_priv_tvlv`, `struct batadv_tvlv_container`, `struct batadv_tvlv_handler`, and `enum batadv_tvlv_handler_flags`. Many sections are feature-gated by `CONFIG_BATMAN_ADV_*`.
- Dependencies: Linux kernel list/RCU/atomic/workqueue/netdevice primitives and `uapi/linux/batadv_packet.h`.
- Integration role: Defines shared ABI/layout within the batman-adv module. The TVLV code specifically relies on `batadv_priv_tvlv` list heads/locks and the handler/container object layouts here.
- Risks: Large shared header means layout changes ripple widely. TVLV handler flags combine policy bits and transient runtime state (`OGM_CALLED`) in one field, which increases coupling to parser behavior.
- Study notes: `struct batadv_tvlv_container` stores payload inline after the struct; code in `tvlv.c` depends on `tvlv + 1` addressing that trailing storage. `struct batadv_tvlv_handler` is RCU-freed, matching handler-list traversal style.
