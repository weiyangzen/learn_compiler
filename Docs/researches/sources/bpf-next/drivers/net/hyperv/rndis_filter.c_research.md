# Research: sources/bpf-next/drivers/net/hyperv/rndis_filter.c

Source group: `group-002682-d96e57826743`
Grouped report: `Docs/researches/groups/group-002682-d96e57826743_research.md`

## `sources/bpf-next/drivers/net/hyperv/rndis_filter.c`
- Purpose: RNDIS protocol layer on top of netvsc/VMBus. It builds control requests, parses responses and indications, configures offloads/RSS/MAC/filtering, and converts RNDIS packet messages into netvsc RX callbacks.
- Important symbols/config: `struct rndis_request` with inline request/response buffers and `hv_netvsc_packet`; request lifecycle helpers `get_rndis_request`/`put_rndis_request`; RX parsers `rndis_filter_receive`, `rndis_filter_receive_data`, `rndis_get_ppi`; device setup/teardown `rndis_filter_device_add/remove`; configuration calls like `rndis_filter_set_offload_params`, `rndis_filter_set_rss_param`, `rndis_filter_set_device_mac`.
- Dependencies/integration: depends on `hyperv_net.h` and `netvsc_trace.h`, uses `netvsc_send` for control packets, and feeds parsed packets into `netvsc_recv_callback` / link indications into `netvsc_linkstatus_callback`. It also sets Linux-visible hw features based on host-reported NDIS offload capabilities.
- Risks: packet parsing is security-sensitive. Length/offset validation is generally careful, but `rndis_get_ppi` logs and `continue`s on invalid `ppi->size`/`ppi_offset` without advancing, which can loop forever on malformed PPIs. Request/response matching relies on shared request-id field placement. Device reconfiguration also mutates `net_device` features and queue counts based on host responses, so partial failures leave rollback complexity.
- Study notes: read the file in three slices: control request machinery, RX parsing, and device capability/bootstrap. The host capability query path (`rndis_query_hwcaps` -> `rndis_netdev_set_hwcaps`) explains most feature bits exposed by `netvsc_drv.c`.
