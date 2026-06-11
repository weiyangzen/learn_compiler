# Research: sources/bpf-next/net/tls/trace.h

Source group: `group-004152-7a8bdef1dee1`
Grouped report: `Docs/researches/groups/group-004152-7a8bdef1dee1_research.md`

## `sources/bpf-next/net/tls/trace.h`
- Purpose: declares TLS trace events for device offload setup, decryption, and resync flows.
- Important symbols/config: `TRACE_SYSTEM tls`; events include `tls_device_offload_set`, `tls_device_decrypted`, `tls_device_rx_resync_send`, `tls_device_rx_resync_nh_schedule`, `tls_device_rx_resync_nh_delay`, `tls_device_tx_resync_req`, `tls_device_tx_resync_send`.
- Dependencies: tracepoint macros, `struct sock`, and `get_unaligned_be64()` for record-number extraction.
- Integration role: observability ABI for runtime tracing of hardware TLS/device interactions.
- Risks: trace field layouts become tooling-visible; record numbers are interpreted as big-endian 64-bit values from byte arrays.
- Study notes: useful for understanding which state transitions matter in device-offload debugging, even though the event call sites are outside this header.
