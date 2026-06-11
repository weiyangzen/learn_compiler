# Research: sources/bpf-next/drivers/net/hyperv/netvsc.c

Source group: `group-002681-e624b682b26f`
Grouped report: `Docs/researches/groups/group-002681-e624b682b26f_research.md`

## `sources/bpf-next/drivers/net/hyperv/netvsc.c`
- Purpose: core Hyper-V NetVSC datapath and host-channel management layer, responsible for VMBus open/close, NVSP negotiation, GPADL-backed send/receive buffers, RX/TX completion handling, NAPI polling, and batched TX.
- Important symbols: `netvsc_switch_datapath()`, `alloc_net_device()`, `netvsc_init_buf()`, `negotiate_nvsp_ver()`, `netvsc_connect_vsp()`, `netvsc_device_add()/remove()`, `netvsc_send()`, `netvsc_send_pkt()`, `netvsc_receive()`, `netvsc_poll()`, `netvsc_channel_cb()`.
- Dependencies/config: depends on VMBus packet APIs, Hyper-V GPADL setup/teardown, NAPI, XDP RX queue registration, RNDIS receive callback (`rndis_filter_receive()`), and Hyper-V isolation handling via DMA bounce mapping.
- Integration role: this is the lower transport engine underneath the visible netdevice driver. It negotiates the highest supported NVSP version, configures NDIS capabilities, allocates shared buffers, processes raw VMBus packets into RNDIS frames, and services TX completions and RX completion acks.
- Risks/study notes: cleanup and error paths are intricate because host protocol version, GPADL teardown rules, and channel rescind behavior all matter. TX batching is optimized around send-buffer sections and may combine copied payloads with direct page-buffer references, so `cp_partial`, `send_buf_index`, and `msd` state are worth tracing carefully. Isolation-mode DMA mapping rewrites page-buffer PFNs to swiotlb bounce addresses and requires symmetric unmap. Host-provided RX metadata is validated aggressively (message type, transfer-page set id, offsets, lengths), which is a strong signal that malformed host input has been a real concern.
