# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/virt/virtchnl.h

Source group: `group-002509-562b0596b642`
Grouped report: `Docs/researches/groups/group-002509-562b0596b642_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/virt/virtchnl.h`
- Purpose: shared declarations/constants for the `ice` virtchnl control path.
- Important symbols: `ICE_MAX_VLAN_PER_VF`, `ICE_MAX_MACADDR_PER_VF`, `ICE_VF_VSI_ID`, quanta helpers/macros, and the large `struct ice_virtchnl_ops` vtable used by `virtchnl.c`.
- Dependencies: includes Linux virtchnl ABI and `ice_vf_lib.h`; under `CONFIG_PCI_IOV` it exposes real APIs, otherwise it provides stubbed no-op / `-EOPNOTSUPP` inlines.
- Integration role: defines the mailbox operation surface area between VF dispatch code and individual feature handlers, and hides SR-IOV support behind compile-time gates.
- Risks: the ops table is wide and manually maintained; missing a function pointer update can silently disable an opcode in one mode. The fake `ICE_VF_VSI_ID` is an ABI choice and must stay stable for guest expectations.
- Study notes: use this header as the index of supported virtchnl operations and compile-time behavior differences with/without `CONFIG_PCI_IOV`.
