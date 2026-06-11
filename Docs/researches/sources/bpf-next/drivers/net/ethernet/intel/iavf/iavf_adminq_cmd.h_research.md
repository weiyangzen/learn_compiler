# Research: sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_adminq_cmd.h

Source group: `group-002491-117028198ecd`
Grouped report: `Docs/researches/groups/group-002491-117028198ecd_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_adminq_cmd.h`
- Purpose: shared Admin Queue opcode and command-structure definitions for the VF.
- Important symbols/config: firmware API version constants, the very large `enum iavf_admin_queue_opc`, compile-time structure-length check macros, `struct iavf_aqc_vsi_properties_data`, RSS key/LUT command structs, and the PF/VF message descriptor format.
- Dependencies/config: includes `linux/net/intel/libie/adminq.h`; most structs are direct overlays of the 16-byte AQ descriptor payload, so the size-check macros are ABI enforcement.
- Integration role: forms the binary contract used by AQ commands and some hardware/VSI property programming; fields like queue mappings, security flags, VLAN flags, and RSS commands are consumed across multiple layers.
- Risks: this file is ABI-sensitive; bit masks, shifts, and struct lengths must match firmware exactly, and even “small” edits can corrupt AQ traffic or silently misprogram hardware.
- Study notes: concentrate on the commands actually referenced in visible code: queue shutdown, PF/VF messaging, RSS key/LUT access, and VSI property/security definitions.
