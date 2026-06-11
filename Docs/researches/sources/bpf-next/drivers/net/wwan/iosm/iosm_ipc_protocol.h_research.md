# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_protocol.h

Source group: `group-002921-69f983e03bf1`
Grouped report: `Docs/researches/groups/group-002921-69f983e03bf1_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_protocol.h`
- Purpose: declares protocol-level constants, shared-memory structures, protocol object state, and exported control/PM APIs.
- Important symbols: doorbell IRQ IDs, `IPC_MEM_MSG_ENTRIES`, timeout constants, `struct ipc_protocol_context_info`, `struct ipc_protocol_device_info`, `struct ipc_protocol_ap_shm`, `struct iosm_protocol`.
- Dependencies/integration: shared by IMEM, PM, PCIe, and protocol ops; describes the AP-visible layout that the modem reads from coherent shared memory.
- Risks/study notes: the shared-memory struct layout is ABI-critical; any field/order/size change would affect modem firmware interoperability, so this header is a key review point for binary-tooling relevance.
