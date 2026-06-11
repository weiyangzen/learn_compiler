# Research: sources/bpf-next/drivers/net/ethernet/intel/igbvf/vf.c

Source group: `group-002515-f4fa8c11772b`
Grouped report: `Docs/researches/groups/group-002515-f4fa8c11772b_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igbvf/vf.c`
- Purpose: VF-side hardware operations table and PF-mediated control routines for MAC reset, init, link checking, MAC/VLAN/unicast programming, multicast updates, and max receive size requests.
- Important symbols/config: `e1000_init_function_pointers_vf()`, `e1000_reset_hw_vf()`, `e1000_check_for_link_vf()`, `e1000_update_mc_addr_list_vf()`, `e1000_set_vfta_vf()`, `e1000_rar_set_vf()`, `e1000_set_uc_addr_vf()`, `e1000_rlpml_set_vf()`.
- Dependencies/integration role: fills `hw->mac.ops` and `hw->mbx.ops.init_params`; almost all hardware state changes are actually mailbox requests to the PF rather than direct register programming.
- Risks/study notes: link status is indirect and can be stale; reset logic depends on PF cooperation and mailbox CTS/ACK/NACK semantics; multicast programming truncates to 30 hash entries per mailbox message with no visible batching continuation.
