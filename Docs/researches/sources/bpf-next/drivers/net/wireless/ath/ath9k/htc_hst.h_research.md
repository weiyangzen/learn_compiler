# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/htc_hst.h

Source group: `group-002762-2abde67ff459`
Grouped report: `Docs/researches/groups/group-002762-2abde67ff459_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/htc_hst.h`
Purpose: ABI/header for the host HTC layer. It defines transport hooks, endpoint/message structures, service IDs, completion flags, and public HTC APIs used by the ath9k HTC driver.

- Important symbols/config:
  - Transport vtable: `struct ath9k_htc_hif` with `start`, `stop`, `sta_drain`, `send`, and control pipe IDs.
  - On-wire HTC headers/messages: `htc_frame_hdr`, `htc_ready_msg`, `htc_config_pipe_msg`, `htc_conn_svc_msg`, `htc_conn_svc_rspmsg`, `htc_comp_msg`, panic payloads.
  - Endpoint/callback state: `struct htc_endpoint`, `struct htc_ep_callbacks`, `struct htc_target`.
  - Service IDs: `WMI_CONTROL_SVC`, `WMI_BEACON_SVC`, `WMI_CAB_SVC`, `WMI_UAPSD_SVC`, `WMI_MGMT_SVC`, `WMI_DATA_*_SVC`.
  - Control flags: `HTC_OP_START_WAIT`, `HTC_OP_CONFIG_PIPE_CREDITS`, `HTC_FLAGS_RECV_TRAILER`.

- Dependencies/integration:
  - Included by both `htc_hst.c` and the higher driver files through `htc.h`.
  - Encodes the firmware-facing control ABI, especially big-endian fields via `__be16`/`__be32` and `__packed`.

- Risks/study notes:
  - `enum htc_endpoint_id` declares a sparse conceptual range ending at `ENDPOINT_MAX = 22`; code must treat it as count/limit, not a concrete usable endpoint.
  - Because these structs are packed wire formats, any field/order change is ABI-breaking.
  - Service ID composition via `MAKE_SERVICE_ID(group,index)` is simple but central; trace these constants when reading service connection code.
