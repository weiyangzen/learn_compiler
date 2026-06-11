# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/virt/allowlist.c

Source group: `group-002508-7b62f047c7ce`
Grouped report: `Docs/researches/groups/group-002508-7b62f047c7ce_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/virt/allowlist.c`
- Purpose: virtchnl opcode allowlisting based on VF lifecycle stage and negotiated capability bits.
- Important symbols: `default_allowlist_opcodes`, `working_allowlist_opcodes`, capability-specific opcode arrays, `ice_vc_set_default_allowlist`, `ice_vc_set_working_allowlist`, `ice_vc_set_caps_allowlist`, and query helper `ice_vc_is_opcode_allowed`.
- Dependencies: `virtchnl` opcodes and VF capability bit definitions, plus the VF bitmap `opcodes_allowlist`.
- Integration role: enforces a least-privilege control plane for PF<->VF messaging. Reset/init code in `ice_vf_lib.c` explicitly resets the allowlist.
- Risks: the `BIT_INDEX(caps)`/`HWEIGHT((caps) - 1)` mapping assumes each capability constant is a single-bit value and that the array size/order stays aligned with capability definitions. A mismatch would silently map capabilities to wrong opcode sets.
- Study notes: there are three phases of permissions: default after VF creation, working after resources are allocated, and cap-gated extras.
