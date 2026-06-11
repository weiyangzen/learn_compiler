# Research: sources/bpf-next/arch/powerpc/platforms/powernv/opal-prd.c

Source group: `group-000847-40d65bb474c9`
Grouped report: `Docs/researches/groups/group-000847-40d65bb474c9_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-prd.c`
- Purpose: implements the userspace-facing OPAL PRD misc device for runtime diagnostics, message exchange, SCOM access, and reserved-memory mmap.
- Important symbols/config: `/dev/opal-prd` via `opal_prd_dev`, queue types `struct opal_prd_msg_queue_item`, `opal_prd_open()/read()/write()/ioctl()/mmap()`, notifier `opal_prd_msg_notifier()`, ioctls `OPAL_PRD_GET_INFO`, `OPAL_PRD_SCOM_READ/WRITE`.
- Dependencies: OPAL PRD message API, OPAL message notifiers `OPAL_MSG_PRD`/`PRD2`, miscdevice, waitqueues/poll, DT `/reserved-memory` children labeled `ibm,prd-label`, XSCOM OPAL calls.
- Integration role: bridges firmware PRD messages to userspace and permits controlled mapping of firmware-designated reserved regions.
- Risks: single-open enforced by `atomic_xchg`; queued messages are reinserted at head on short user buffers/copy faults; range validation trusts DT reserved-memory labels and only checks containment/overflow.
- Study notes: `release()` always sends a `FINI` message to firmware; `mmap` uses raw PFN remap after validation, so ABI expectations with userspace are tight.
