# Research: sources/bpf-next/net/batman-adv/bat_v_ogm.h

Source group: `group-004027-087f3bbe2be4`
Grouped report: `Docs/researches/groups/group-004027-087f3bbe2be4_research.md`

## `sources/bpf-next/net/batman-adv/bat_v_ogm.h`
- Purpose: public interface for BATMAN_V OGM lifecycle, interface hooks, originator lookup, primary-interface updates, and packet receive entrypoints.
- Important symbols: `batadv_v_ogm_init/free`, `batadv_v_ogm_aggr_work`, `batadv_v_ogm_iface_enable/disable`, `batadv_v_ogm_orig_get`, `batadv_v_ogm_primary_iface_set`, `batadv_v_ogm_packet_recv`.
- Dependencies/integration: depends on `struct batadv_priv`, `batadv_hard_iface`, `sk_buff`, and workqueue types; this header is the contract other subsystems use to drive BATMAN_V OGM behavior.
- Risks/study notes: implementation is not visible here, so only API shape is knowable; study this alongside BATMAN_V mesh/interface init and receive-path registration to see when these hooks fire.
