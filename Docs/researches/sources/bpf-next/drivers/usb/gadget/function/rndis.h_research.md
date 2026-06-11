# Research: sources/bpf-next/drivers/usb/gadget/function/rndis.h

Source group: `group-003418-221a57338000`
Grouped report: `Docs/researches/groups/group-003418-221a57338000_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/rndis.h`
- Purpose: wire-format and runtime-state header for the gadget-side RNDIS implementation.
- Important symbols/configuration: all core RNDIS message structs, packed `struct rndis_packet_msg_type`, `enum rndis_state`, `rndis_resp_t`, `rndis_params`, size constants `RNDIS_MAXIMUM_FRAME_SIZE`/`RNDIS_MAX_TOTAL_SIZE`, and exported parser/helper prototypes.
- Dependencies: kernel `linux/rndis.h`, `u_ether.h`, and local `ndis.h`.
- Integration role: shared contract between `rndis.c` and USB Ethernet gadget code for message parsing, parameter registration, header wrapping, and response retrieval.
- Risks: ABI-sensitive structures depend on exact little-endian field ordering; `rndis_params` mixes link state, callback hooks, and response queue state, so misuse can corrupt control-plane sequencing.
- Study notes: `rndis_packet_msg_type` is explicitly packed because it is copied directly onto network SKB data.
