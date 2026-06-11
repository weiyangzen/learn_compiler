# Research: sources/bpf-next/drivers/crypto/ccp/tee-dev.c

Source group: `group-001230-c37028e7b025`
Grouped report: `Docs/researches/groups/group-001230-c37028e7b025_research.md`

## `sources/bpf-next/drivers/crypto/ccp/tee-dev.c`
- Purpose: implements the AMD TEE host interface using a shared ring buffer between host and PSP Trusted OS.
- Important symbols: ring lifecycle (`tee_alloc_ring`, `tee_init_ring`, `tee_destroy_ring`), mailbox init/destroy commands, ring submission (`tee_submit_cmd`), completion polling (`tee_wait_cmd_completion`), and exported `psp_tee_process_cmd()`.
- Dependencies/integration: depends on base PSP mailbox commands (`PSP_CMD_TEE_RING_INIT/DESTROY`), TEE-specific register offsets from `tee_vdata`, and master PSP lookup. The ring buffer is physical-address based, not DMA-address based.
- Risks: `psp_dead` is a file-global kill switch; a timeout or mailbox failure disables further TEE use. Ring-full polling is coarse and completion polling is time-based rather than interrupt-driven.
- Study notes: this is a separate transport model from the mailbox-based features. The host writes commands into a circular 1024-byte-entry ring and the firmware mutates entries in place.
