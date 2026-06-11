# Research: sources/bpf-next/include/net/tls.h

Source group: `group-003841-c7f766a5d2b3`
Grouped report: `Docs/researches/groups/group-003841-c7f766a5d2b3_research.md`

## `sources/bpf-next/include/net/tls.h`

- Purpose: core kTLS internal types/constants for software TX/RX, device offload, record tracking, and resynchronization.
- Important symbols/configuration: protocol constants (`TLS_MAX_PAYLOAD_SIZE`, header/AAD/IV/tag sizes), config enum (`TLS_BASE`, `TLS_SW`, `TLS_HW`, `TLS_HW_RECORD`), primary context structs `tls_context`, `tls_sw_context_{tx,rx}`, `tls_offload_context_{tx,rx}`, `tls_record_info`, `tlsdev_ops`, and flags in `enum tls_context_flags`.
- Dependencies: crypto AEAD API, socket/TCP internals (`icsk_ulp_data`), workqueues, scatterlists, `net_device`, `uapi/linux/tls.h`; optional device helpers are gated by `CONFIG_TLS_DEVICE`.
- Integration role: central internal ABI between kTLS core, software crypto path, strparser receive path, and NIC offload drivers; helper accessors (`tls_get_ctx()`, `tls_sw_ctx_rx()`, `tls_offload_ctx_tx()`, resync setters/checkers) are the glue.
- Risks/study notes: struct layout matters because drivers treat `driver_state[]` as in-place private storage and `tls_offload_context_rx` requires `sw` as first member; many fields are concurrency-sensitive (`refcount`, RCU netdev pointer, atomic resync flags); offload detection relies on function-pointer identity checks, which is subtle but deliberate.
