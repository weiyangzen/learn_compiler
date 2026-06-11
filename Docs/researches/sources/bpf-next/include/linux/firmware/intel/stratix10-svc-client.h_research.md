# Research: sources/bpf-next/include/linux/firmware/intel/stratix10-svc-client.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/firmware/intel/stratix10-svc-client.h`
- Purpose: higher-level client API for the Stratix10 service layer that wraps secure firmware services.
- Important symbols: client names (`SVC_CLIENT_*`), status-bit indices, command enum `stratix10_svc_command_code`, message/response structs, client registration struct, synchronous channel/memory/send/done APIs, and async channel APIs (`add_async_client`, `async_send`, `async_poll`, `async_done`).
- Dependencies/integration: sits above the low-level SMC/mailbox protocol and exposes a device-centric service-channel abstraction to FPGA/RSU/FCS/HWMON drivers.
- Risks/study notes: status values are documented as “bit number”, not masks, so consumers must interpret them carefully. Payload pointers imply shared DMA-capable memory management via service-layer alloc/free helpers.
