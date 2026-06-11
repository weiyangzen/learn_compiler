# Research: sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_virtchnl_pf.h

Source group: `group-002491-117028198ecd`
Grouped report: `Docs/researches/groups/group-002491-117028198ecd_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_virtchnl_pf.h`
- Purpose: public PF/VF virtualization header for `i40e`, declaring VF state/capability enums, the PF-owned `struct i40e_vf`, ADq channel bookkeeping, and exported PF-side virtchnl/SR-IOV entry points.
- Important symbols: `enum i40e_vf_states`, `enum i40e_vf_capabilities`, `struct i40evf_channel`, and `struct i40e_vf`; the VF struct carries negotiated caps, default MAC, port VLAN, queue counts, trust/spoof state, ADq/RDMA state, and cloud-filter bookkeeping.
- Dependencies/config: includes `<linux/avf/virtchnl.h>`, `<linux/netdevice.h>`, and `i40e_type.h`; defines protocol constants such as `I40E_MAX_VLANID`, `I40E_VIRTCHNL_SUPPORTED_QTYPES`, wait counts, and VLAN bit masks shared by PF control paths.
- Integration role: this header is the contract between the large PF implementation file and the rest of the `i40e` driver, especially netdev ops, SR-IOV setup, VFLR handling, and link/reset notification paths.
- Risks: many booleans and counters in `struct i40e_vf` are cross-coupled at runtime; any ABI-visible change to field semantics affects reset persistence, VF policy enforcement, and PF/VF message handling.
- Study notes: read this before the `.c` file; it provides the vocabulary for understanding which VF fields persist across reset versus which are recomputed from hardware allocation.
