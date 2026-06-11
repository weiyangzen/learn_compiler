# Research: sources/bpf-next/drivers/thunderbolt/ctl.c

Source group: `group-003368-f77714e8f2b3`
Grouped report: `Docs/researches/groups/group-003368-f77714e8f2b3_research.md`

## `sources/bpf-next/drivers/thunderbolt/ctl.c`
- Purpose: implementation of the Thunderbolt control channel: packet allocation, TX/RX rings, request queueing, synchronous/asynchronous config transactions, event dispatch, CRC validation, and protocol-specific error handling.
- Important symbols: `struct tb_ctl`; request lifecycle helpers `tb_cfg_request_alloc/get/put`, enqueue/dequeue/find, `tb_cfg_request()` and `tb_cfg_request_sync()`; packet helpers `tb_ctl_tx()`, RX callback `tb_ctl_rx_callback()`; config operations `tb_cfg_read_raw()`, `tb_cfg_write_raw()`, `tb_cfg_read()`, `tb_cfg_write()`, `tb_cfg_reset()`, `tb_cfg_ack_notification()`, `tb_cfg_ack_plug()`, `tb_cfg_get_upstream_port()`.
- Dependencies: rings/NHI/messages from `ctl.h` and deeper Thunderbolt core, CRC32C, DMA pool, workqueues, tracing via `CREATE_TRACE_POINTS` and `trace.h`.
- Integration role: protocol engine underneath most Thunderbolt router/switch configuration access and hotplug/event processing.
- Risks: RX dispatch accepts any `TB_CFG_PKG_ERROR` as a request match in `tb_cfg_match()`, so correctness relies on later parsing and per-request context. `tb_cfg_request_cancel()` uses a global waitqueue and flag choreography that is subtle under races. Timeout retry loops are fixed at `TB_CTL_RETRIES=4` with small sleep windows. `tb_ctl_stop()` warns but then drops the request queue wholesale.
- Study notes: control payloads are big-endian on the wire; code converts with `cpu_to_be32_array()`/`be32_to_cpu_array()` and appends a CRC over the payload only.
