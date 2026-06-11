# Research: sources/bpf-next/net/batman-adv/tvlv.h

Source group: `group-004030-bdfc26e042e1`
Grouped report: `Docs/researches/groups/group-004030-bdfc26e042e1_research.md`

## `sources/bpf-next/net/batman-adv/tvlv.h`
- Purpose: Public interface for the batman-adv TVLV subsystem.
- Important symbols: API surface for container registration/appending, OGM receive, handler registration, generic processing, and TVLV unicast send.
- Dependencies: `struct batadv_priv`, `struct batadv_orig_node`, `struct sk_buff`, and batman packet structs.
- Integration role: Declares the contract used by other batman-adv subsystems that want to publish or consume TVLV extensions.
- Risks: Header exposes raw callback signatures and untyped `void *tvlv_value`; payload interpretation and bounds discipline are entirely caller-defined.
- Study notes: `batadv_tvlv_containers_process()` is the generic parser; `batadv_tvlv_ogm_receive()` is a thin OGM-specific wrapper.
