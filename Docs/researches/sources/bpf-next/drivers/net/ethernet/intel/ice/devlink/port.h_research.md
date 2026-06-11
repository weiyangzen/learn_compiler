# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/devlink/port.h

Source group: `group-002494-ec8cf0a4eb8f`
Grouped report: `Docs/researches/groups/group-002494-ec8cf0a4eb8f_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/devlink/port.h`
- Purpose: shared definitions for devlink port support, especially dynamically added SF ports.
- Important symbols/configuration: `struct ice_dynamic_port` stores admin MAC, active/attached flags, devlink port, PF/VSI linkage, representor ID, SF number, and flavour-specific union data; `ice_devlink_port_to_dyn()` is the primary cast helper.
- Dependencies: includes core `ice.h` and `ice_sf_eth.h` because the dynamic-port object straddles core VSI state and SF Ethernet implementation.
- Integration role: provides the object model that `port.c` and SF/eswitch code share while creating and controlling dynamic devlink ports.
- Risks: the bitfield flags and embedded union make object lifetime/order important; comments note “attached” but typo “prot” hints the header is lightly polished rather than normative.
- Study notes: `struct ice_vsi.params.sf` in `ice.h` points back to this structure for SF VSIs, which is how scheduler/export code recognizes SF leaves.
