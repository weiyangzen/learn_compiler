# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/virt/allowlist.h

Source group: `group-002508-7b62f047c7ce`
Grouped report: `Docs/researches/groups/group-002508-7b62f047c7ce_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/virt/allowlist.h`
- Purpose: declarations for virtchnl opcode allowlist helpers.
- Important symbols: query helper plus setters for default, working, and caps-based allowlists.
- Dependencies: `ice.h` for VF definitions.
- Integration role: tiny policy interface shared by VF reset and virtchnl message-handling code.
- Risks: none in the header itself; correctness depends on consistent capability/opcode tables in the `.c`.
- Study notes: pair this with `ice_initialize_vf_entry` and reset paths to see when the allowlist gets rebuilt.
