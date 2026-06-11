# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_ipc.h

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_ipc.h`
- Purpose: IPC protocol and state definitions.
- Important symbols: boot channel/data magic (`IVPU_IPC_CHAN_BOOT_MSG`, `IVPU_IPC_BOOT_MSG_DATA_ADDR`), alignment/status constants, `struct ivpu_ipc_hdr`, consumer/RX message/state structs, and transport API declarations.
- Dependencies/integration: shared contract between IRQ path, JSM request helpers, boot wait loop, and firmware-shared memory layout.
- Risks/study notes: `struct ivpu_ipc_hdr` is `__packed __aligned(IVPU_IPC_ALIGNMENT)`, so both layout and alignment are part of the firmware ABI.
