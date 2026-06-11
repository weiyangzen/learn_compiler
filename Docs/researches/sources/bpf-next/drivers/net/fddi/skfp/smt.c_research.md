# Research: sources/bpf-next/drivers/net/fddi/skfp/smt.c

Source group: `group-002680-96c9e09a49b1`
Grouped report: `Docs/researches/groups/group-002680-96c9e09a49b1_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/smt.c`
- Purpose: Implements the SMT agent and frame handling for FDDI station management: NIF/SIF/ECF/RDF processing, periodic maintenance, parameter encoding/decoding, neighbor tracking, and PMF/SRF-related helpers.
- Important symbols/config: `SMT_TID_MAGIC`, `smt_agent_init`, `smt_agent_task`, `smt_event`, `smt_received_pack`, `smt_send_frame`, `smt_send_nif`, `smt_send_ecf`, `smt_send_sif_config`, `smt_send_sif_operation`, `smt_build_frame`, `smt_get_tid`, `smt_swap_para`. Behavior is heavily compiled by `SLIM_SMT`, `BOOT`, `ESS`, `SBA`, `CONCENTRATOR`, `LITTLE_ENDIAN`, `USE_CAN_ADDR`.
- Dependencies: Deeply tied to `struct s_smc` MIB/state-machine fields and external services such as `queue_event`, `smt_srf_event`, `mac_update_counter`, `smt_get_mbuf`, `smt_send_mbuf`, `pcm/ecm/cfm/rmt`, and optional ESS/SBA modules.
- Integration role: This is the FDDI management-plane engine. Drivers hand SMT/NSA/local frames here; this code updates MIB state, emits replies/events, and periodically checks neighbor/LEM/error conditions.
- Risks:
  - Endianness handling is manual and format-string driven; mistakes in `smt_pdef`/`smt_string_swap` can silently corrupt protocol fields.
  - Address comparisons use unaligned `u_short` casts over byte arrays.
  - Frame parsing trusts many opaque structure layouts and uses pointer walking over variable-length parameters.
  - Neighbor expiration and duplicate-address logic is time-based and stateful; regressions here would be hard to validate without hardware.
- Study notes: The most useful path is `smt_received_pack()` because it shows class/type dispatch, version validation, mandatory parameter checks, NIF-based UNA/DNA maintenance, and when replies or RDF rejections are generated.
