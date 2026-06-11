# Research: sources/bpf-next/drivers/net/bonding/bond_alb.c

Source group: `group-002352-e3f0a5864e5e`
Grouped report: `Docs/researches/groups/group-002352-e3f0a5864e5e_research.md`

## `sources/bpf-next/drivers/net/bonding/bond_alb.c`
- Purpose: transmit load balancing (TLB) and adaptive load balancing (ALB/RLB) mode implementation, covering per-destination TX slave selection, receive load balancing via ARP rewriting, MAC shuffling, and periodic learning/update work.
- Important symbols/config: TLB uses `tlb_client_info` hash state, `tlb_choose_channel()`, and `tlb_clear_slave()` to assign flows by load; RLB uses `rlb_client_info` tables keyed by ARP-derived IP hashes, with `rlb_choose_channel()`, `rlb_update_rx_clients()`, `rlb_rebalance()`, and ARP receive hook `rlb_arp_recv()`; MAC-management helpers such as `alb_set_slave_mac_addr()`, `alb_swap_mac_addr()`, `alb_fasten_mac_swap()`, and `alb_handle_addr_collision_on_attach()` are central to ALB correctness.
- Dependencies/integration: tied into bonding through exported init/deinit, slave lifecycle hooks, active-slave changes, and transmit selectors (`bond_xmit_tlb_slave_get`, `bond_xmit_alb_slave_get`); depends on ARP/IPv6/ND parsing, VLAN tagging helpers, upper-device walks, and periodic workqueue execution in `bond_alb_monitor()`.
- Risks/study notes: this file is full of stateful tables plus MAC address side effects, so race analysis matters; comments explicitly require RTNL or `mode_lock` in many helpers and the behavior depends on honoring that contract; RLB correctness is especially dependent on ARP timing, client update retries/delays, and switch learning behavior.
