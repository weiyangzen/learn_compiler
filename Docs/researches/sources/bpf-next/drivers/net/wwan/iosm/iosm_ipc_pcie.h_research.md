# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_pcie.h

Source group: `group-002921-69f983e03bf1`
Grouped report: `Docs/researches/groups/group-002921-69f983e03bf1_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_pcie.h`
- Purpose: declares the PCIe device object, DMA skb control block, sleep-state enum, and exported PCIe helper APIs.
- Important symbols: `struct iosm_pcie`, `struct ipc_skb_cb`, `enum ipc_ul_usr_op`, BAR/doorbell constants, `IPC_MSI_VECTORS`.
- Dependencies/integration: used nearly everywhere transport buffers move; `IPC_CB()` from `imem.h` overlays this control block onto skb private storage.
- Risks/study notes: the skb control block layout is part of internal ABI across IMEM/MUX/PCIe paths, so any extension must fit within `skb->cb`.
