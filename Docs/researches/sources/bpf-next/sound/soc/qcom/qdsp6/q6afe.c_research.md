# Research: sources/bpf-next/sound/soc/qcom/qdsp6/q6afe.c

Source group: `group-004378-ba17b8ea4a73`
Grouped report: `Docs/researches/groups/group-004378-ba17b8ea4a73_research.md`

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6afe.c`
- Purpose: Qualcomm QDSP6 AFE APR service driver. It translates Linux-side port/clock operations into AFE APR packets, manages per-port state, and starts/stops hardware-facing audio endpoints.
- Important symbols/config: `struct q6afe`, `struct q6afe_port`, `port_maps[]`, `afe_apr_send_pkt()`, `q6afe_port_get_from_id()`, `q6afe_port_start()`, `q6afe_port_stop()`, and the many `AFE_PORT_ID_*` / `AFE_PARAM_ID_*` constants. `TIMEOUT_MS` gates all synchronous APR waits.
- Dependencies: APR transport (`linux/soc/qcom/apr.h`), ADSP service-version helper `q6core_get_svc_api_info()`, ALSA DAI format macros, and port IDs from `dt-bindings/sound/qcom,q6afe.h`.
- Integration role: backend control plane for MI2S, SLIMbus, TDM, HDMI/DP, codec DMA, USB, and LPASS clock voting. Other qdsp6 audio drivers obtain `q6afe_port` handles, populate `port->port_cfg`, then call start/stop/clock helpers.
- Risks: synchronous command path serializes on one `afe->lock`, so one stalled DSP response blocks all AFE commands; `q6afe_vote_lpass_core_hw()` takes `client_handle` output but never stores anything into it; `q6afe_usb_port_prepare()` only fills sample/width/channel fields while later USB helpers use `endian` and `service_interval` fields that are not exposed in public `q6afe_usb_cfg`; `q6afe_cdc_dma_port_prepare()` only sets `active_channels_mask` when caller passes zero, leaving caller-provided nonzero masks ignored.
- Study notes: the file is mostly ABI description plus packet builders. The main flow is `prepare config -> set param(s) -> device start`, with APR callback demultiplexing responses by `hdr->token` into the matching `q6afe_port`.
