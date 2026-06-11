# Research: sources/bpf-next/include/linux/firmware/thead/thead,th1520-aon.h

Source group: `group-003757-5b5527aec2bd`
Grouped report: `Docs/researches/groups/group-003757-5b5527aec2bd_research.md`

## `sources/bpf-next/include/linux/firmware/thead/thead,th1520-aon.h`
- Purpose: ABI header for T-Head TH1520 always-on (AON) RPC services covering PM, misc control, watchdog, sys, and low-power management.
- Important symbols/config:
  - Protocol constants: `AON_RPC_MSG_MAGIC`, `TH1520_AON_RPC_VERSION`, `TH1520_AON_RPC_MSG_NUM`.
  - Service/function enums: `th1520_aon_rpc_svc`, `*_func` enums per service.
  - Packed wire structs: `struct th1520_aon_rpc_msg_hdr`, `struct th1520_aon_rpc_ack_common`.
  - Bitfield-like macros over `hdr->svc`: `RPC_GET/SET_*`.
  - Public API: `th1520_aon_init/deinit`, `th1520_aon_call_rpc`, `th1520_aon_power_update`.
- Dependencies: device model, fixed-width integer types.
- Integration role: shared contract between kernel drivers and AON firmware transport implementation.
- Risks: `RPC_SET_*` macros use `|=` rather than clear-and-set, so callers must initialize header fields first or risk stale flag bits; packed/aligned wire structs are ABI-sensitive.
- Study notes: power island IDs and PM power mode constants are likely consumed by power-domain or watchdog drivers.
