# Research: sources/bpf-next/drivers/net/hyperv/netvsc_trace.h

Source group: `group-002682-d96e57826743`
Grouped report: `Docs/researches/groups/group-002682-d96e57826743_research.md`

## `sources/bpf-next/drivers/net/hyperv/netvsc_trace.h`
- Purpose: declares ftrace tracepoints for RNDIS and NVSP control traffic.
- Important symbols/config: enum exports via `TRACE_DEFINE_ENUM`; symbolic printers `show_rndis_type` and `show_nvsp_type`; event class `rndis_msg_class`; concrete events `rndis_send`, `rndis_recv`, `nvsp_send`, `nvsp_send_pkt`, `nvsp_recv`; `TRACE_INCLUDE_PATH ../../drivers/net/hyperv`.
- Dependencies/integration: uses kernel tracepoint infrastructure and netvsc protocol structs (`rndis_message`, `nvsp_message`, `vmbus_channel`). The driver and filter code can instrument protocol exchanges without custom printk formatting.
- Risks: field extraction assumes message layouts, e.g. `req_id` is read through `msg->msg.init_req.req_id` for all request-like messages. That is valid only because those message types share the leading request-id field layout.
- Study notes: useful for reconstructing control-plane flows: RNDIS request/response sequencing, NVSP initialization, subchannel allocation, RSS indirection setup, and datapath switching.
