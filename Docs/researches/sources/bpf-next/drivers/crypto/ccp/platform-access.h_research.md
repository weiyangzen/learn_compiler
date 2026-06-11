# Research: sources/bpf-next/drivers/crypto/ccp/platform-access.h

Source group: `group-001230-c37028e7b025`
Grouped report: `Docs/researches/groups/group-001230-c37028e7b025_research.md`

## `sources/bpf-next/drivers/crypto/ccp/platform-access.h`
- Purpose: internal state definition for PSP platform-access support.
- Important symbols: `struct psp_platform_access_device` holds device/PSP pointers, register vdata, mailbox/doorbell mutexes, and opaque platform access data.
- Dependencies/integration: tied to `psp-dev.h` and `linux/psp-platform-access.h`; init/destroy are called from PSP lifecycle code.
- Risks: `platform_access_data` is opaque and unused here; future users must manage ownership carefully.
- Study notes: the presence of separate `mailbox_mutex` and `doorbell_mutex` mirrors the two command paths implemented in `platform-access.c`.
