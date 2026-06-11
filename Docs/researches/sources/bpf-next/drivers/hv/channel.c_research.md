# Research: sources/bpf-next/drivers/hv/channel.c

Source group: `group-001874-86109fd5334e`
Grouped report: `Docs/researches/groups/group-001874-86109fd5334e_research.md`

## `sources/bpf-next/drivers/hv/channel.c`
- Purpose: core Hyper-V VMBus channel transport logic: ring allocation/open/close, GPADL establishment/teardown, channel retargeting, event signaling, packet send/receive helpers, and request-ID tracking.
- Important symbols: GPADL helpers (`hv_gpadl_size`, `hv_ring_gpadl_send_hvpgoffset`, `hv_gpadl_hvpfn`, `create_gpadl_header`, `__vmbus_establish_gpadl`, `vmbus_teardown_gpadl`) encode the Hyper-V memory layout contract; channel lifecycle is centered on `vmbus_alloc_ring()`, `__vmbus_open()`, `vmbus_open()`, `vmbus_close_internal()`, and `vmbus_disconnect_ring()`; request tracking uses `vmbus_alloc_requestor()`, `vmbus_next_request_id()`, and `vmbus_request_addr_match()`.
- Dependencies/integration: relies on global `vmbus_connection`, Hyper-V message posting/completion infrastructure, `hv_ringbuffer_*` helpers, page encryption state APIs (`set_memory_decrypted/encrypted`), tasklets, and protocol structs from `hyperv_vmbus.h`.
- Risks: CoCo/host-visibility handling intentionally leaks memory if reencryption state is uncertain; open/close paths interleave host protocol messages, completion waits, ring init, and rescind handling, so failure unwinding is complex; requestor IDs reserve 0 and use a freelist-in-array plus bitmap, which is efficient but easy to misuse if `rqstor_size` is unset. GPADL size math is Hyper-V-page-based and differs from guest page layout for rings.
- Study notes: if studying protocol details, start with GPADL helpers and `__vmbus_open()`. If studying guest driver APIs, the stable surface is `vmbus_open/close`, `vmbus_sendpacket*`, `vmbus_recvpacket*`, and request-ID helpers.
