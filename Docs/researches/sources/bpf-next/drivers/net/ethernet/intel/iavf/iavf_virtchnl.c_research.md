# Research: sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_virtchnl.c

Source group: `group-002493-1251688c7ceb`
Grouped report: `Docs/researches/groups/group-002493-1251688c7ceb_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_virtchnl.c`
- Purpose: VF control-plane messaging over virtchnl: PF communication helpers, capability negotiation, queue configuration, VLAN/MAC/filter management, QoS/channel controls, PTP capability/time messaging, and asynchronous completion handling.
- Important symbols: `iavf_send_pf_msg()` is the central send wrapper; `iavf_poll_virtchnl_msg()` supports blocking version/config fetches; `iavf_send_vf_ptp_caps_msg()`/`iavf_get_vf_ptp_caps()` negotiate PTP; `iavf_configure_queues()` propagates Rx PTP flags; `iavf_virtchnl_send_ptp_cmd()` drains the queued PTP AQ list; `iavf_virtchnl_completion()` is the large state machine for all async replies/events.
- Dependencies/configuration: depends on `virtchnl` opcodes/structs, admin queue helpers, many adapter flags/state bits/macros from headers not shown, optional `CONFIG_PTP_1588_CLOCK`, and kernel synchronization primitives.
- Integration role: orchestrates nearly all non-fast-path behavior. For PTP specifically, it negotiates caps, enables queue-level Rx timestamp flags, services queued time-read commands, and updates cached PHC time on completion.
- Risks: `adapter->current_op` serializes most control traffic, so any missed reset to `VIRTCHNL_OP_UNKNOWN` can stall the control plane; many request builders split oversized payloads manually; completion handling is broad and stateful, making regression risk high around resets and rejected PF operations.
- Study notes: for this subset, the most relevant control flow is PTP-related: capability request -> completion updates `adapter->ptp.hw_caps` -> `iavf_ptp_process_caps()` -> queue config sets `VIRTCHNL_PTP_RX_TSTAMP` -> time reads complete via `iavf_virtchnl_ptp_get_time()`.
