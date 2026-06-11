# Research: sources/bpf-next/drivers/thunderbolt/trace.h

Source group: `group-003371-a175a2a4f3a5`
Grouped report: `Docs/researches/groups/group-003371-a175a2a4f3a5_research.md`

## `sources/bpf-next/drivers/thunderbolt/trace.h`
- Purpose: tracepoint definitions for raw Thunderbolt control traffic, including TX, RX, and event frames with lightweight packet decoding in `TP_printk`.
- Important symbols: `show_type_name()`, helper formatters `show_data_read_write()`, `show_data_error()`, `show_data_event()`, `show_route()`, `show_data()`, event class `tb_raw`, and concrete tracepoints `tb_tx`, `tb_event`, `tb_rx`.
- Dependencies: kernel tracing headers, `tb_msgs.h` packet layouts, and an external `tb_cfg_get_route()` helper for route decoding.
- Integration role: observability layer for control-channel debugging. It decodes known packet families enough to print route, addressing, errors, plug events, and raw dword payloads.
- Risks: helpers cast raw `u32 *` buffers directly to packed message structs, so incorrect `type`/`size` pairing can misformat output. The trace buffer stores `size / 4` dwords, assuming 32-bit alignment of payload sizes.
- Study notes: useful for correlating runtime control traffic with the message schemas in `tb_msgs.h`; ICM traffic is explicitly treated as host-router targeted with `route=0`.
