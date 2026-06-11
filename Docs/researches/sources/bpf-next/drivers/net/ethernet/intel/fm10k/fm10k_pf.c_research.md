# Research: sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_pf.c

Source group: `group-002485-4cb571f2381f`
Grouped report: `Docs/researches/groups/group-002485-4cb571f2381f_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_pf.c`
- PF-side FM10K control plane: reset/init, queue and interrupt setup, GLORT/VLAN programming, PF<->switch mailbox messaging, and SR-IOV/VF resource management.
- Important symbols: `fm10k_reset_hw_pf`, `fm10k_init_hw_pf`, `fm10k_update_vlan_pf`, `fm10k_update_xc_addr_pf`, `fm10k_configure_dglort_map_pf`, `fm10k_iov_assign_resources_pf`, `fm10k_iov_reset_resources_pf`, `fm10k_update_hw_stats_pf`, and the final `mac_ops_pf` / `iov_ops_pf` vtables.
- Dependencies are mostly register/macro definitions from `fm10k_type.h`, TLV helpers from `fm10k_tlv.*`, VF message definitions from `fm10k_vf.h`, and generic helpers such as `fm10k_disable_queues_generic`, `fm10k_get_host_state_generic`, `fm10k_sm_mbx_init`.
- Integration role: this is the PF implementation backing `fm10k_pf_info`; higher layers bind through `fm10k_info.get_invariants`, then dispatch all PF hardware/IOV operations through the ops tables.
- Risks: heavy reliance on register ordering and mailbox side effects; VF init paths temporarily repurpose `TDBAL/TDBAH/TDLEN` to pass MAC/ITR metadata; `fm10k_update_vlan_pf` uses packed `vid/len` semantics and unsigned decrement/underflow termination that is correct-looking but easy to misread or break.
- Study notes: GLORT validity is checked by masking against `hw->mac.dglort_map`; PF stats use `TXQCTL(0)` as a reset canary; ARI support directly changes `total_vfs` from 7 to 64; many “enable/disable port” flows are split between hardware register state and switch API mailbox requests.
