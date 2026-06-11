# Research: sources/bpf-next/include/linux/hsi/hsi.h

Source group: `group-003761-805f7e474c15`
Grouped report: `Docs/researches/groups/group-003761-805f7e474c15_research.md`

## `sources/bpf-next/include/linux/hsi/hsi.h`
- Purpose: full core API for the HSI subsystem, covering board data, clients, ports, controllers, configuration, asynchronous messages, eventing, and registration.
- Important symbols: configuration/status/event enums, `struct hsi_channel`, `hsi_config`, `hsi_board_info`, `hsi_client`, `hsi_client_driver`, `hsi_msg`, `hsi_port`, `hsi_controller`, registration/claim/release APIs, DT client helpers, and client-facing inline wrappers (`hsi_setup`, `hsi_flush`, `hsi_async_read/write`, `hsi_start_tx/stop_tx`).
- Dependencies/integration: depends on device model, scatter-gather, notifier chains, lists, modules, mutexes, and optional OF/boardinfo support. It defines both provider-side and client-side contracts.
- Risks: sharing and claiming ports is explicit and enforced; many inline APIs return `-EACCES` if the client has not claimed the port. `struct hsi_msg` ownership/lifetime depends on async completion and optional destructor semantics.
- Study notes: the subsystem model is controller -> ports -> clients -> async messages. `struct hsi_port` callback table is the provider implementation seam.
