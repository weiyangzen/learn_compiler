# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vf_lib.h

Source group: `group-002508-7b62f047c7ce`
Grouped report: `Docs/researches/groups/group-002508-7b62f047c7ce_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vf_lib.h`
- Purpose: public VF library interface plus core VF data structures, state bits, capability bits, iterators, and `CONFIG_PCI_IOV` stubs.
- Important symbols: `struct ice_vf` is the central per-VF object; `struct ice_vf_ops` abstracts hardware-generation-specific reset/mailbox behavior; `struct ice_vfs` owns the VF hash table; `ICE_VF_STATE_*` and `ICE_VF_RESET_*` control runtime behavior.
- Dependencies: pulls in `virtchnl`, flow/FDIR types, VLAN ops, devlink, PCI, bitmaps, and hashtable infrastructure.
- Integration role: defines the ABI inside the driver for all VF-aware code. The inline accessors for port VLAN and LLDP state are widely reusable and encode policy such as “LLDP enabled only if trusted and LLDP MAC count is non-zero”.
- Risks: large `struct ice_vf` mixes lifetime-managed pointers, runtime flags, filter/rate/VLAN state, mailbox state, and devlink data; callers must respect lock/refcount rules documented around the hash table iterators and `ice_get_vf_by_id`.
- Study notes: `ice_for_each_vf` requires `table_lock`; `ice_for_each_vf_rcu` requires `rcu_read_lock()` and non-sleeping loops. The non-IOV stubs matter because they shape how the rest of the driver compiles out virtualization support cleanly.
