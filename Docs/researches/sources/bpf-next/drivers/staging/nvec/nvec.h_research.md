# Research: sources/bpf-next/drivers/staging/nvec/nvec.h

Source group: `group-003342-c9f9c30c70ee`
Grouped report: `Docs/researches/groups/group-003342-c9f9c30c70ee_research.md`

## `sources/bpf-next/drivers/staging/nvec/nvec.h`
- Purpose: shared NVEC transport ABI between the core driver and its child drivers.
- Key symbols: `NVEC_POOL_SIZE`, `NVEC_MSG_SIZE`, `enum nvec_event_size`, `enum nvec_msg_type`, `struct nvec_msg`, `struct nvec_chip`, and exported prototypes (`nvec_write_async`, `nvec_write_sync`, notifier registration, `nvec_msg_free`).
- Dependencies/integration: core owns `struct nvec_chip`; child platform drivers retrieve it from `pdev->dev.parent` and use these APIs for command/notification exchange.
- Risks: the header documents that TX and RX message formats differ and are “not documented yet”; consumers need to parse raw payloads carefully.
- Study notes: `struct nvec_chip` contains both transport state machine fields and synchronization primitives, so this header is effectively the internal driver ABI.
