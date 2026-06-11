# Research: sources/bpf-next/drivers/crypto/ccp/tee-dev.h

Source group: `group-001230-c37028e7b025`
Grouped report: `Docs/researches/groups/group-001230-c37028e7b025_research.md`

## `sources/bpf-next/drivers/crypto/ccp/tee-dev.h`
- Purpose: internal ABI for the TEE ring-buffer transport.
- Important symbols: timeout and buffer-size constants, `struct tee_init_ring_cmd`, `struct ring_buf_manager`, `struct psp_tee_device`, command/response state enums, and packed `struct tee_ring_cmd` of fixed 1024-byte size.
- Dependencies/integration: shared by `tee-dev.c` and consumers of exported TEE APIs.
- Risks: fixed-size packed ring entry layout is protocol-critical; `MAX_BUFFER_SIZE` is derived from that 1024-byte total.
- Study notes: the header clearly documents the ring protocol state machine used by `psp_tee_process_cmd()`.
