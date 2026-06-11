# Research: sources/bpf-next/include/linux/psp-platform-access.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/psp-platform-access.h`
Purpose: exported AMD PSP platform-access mailbox API for non-CCP drivers. Important symbols are `enum psp_platform_access_msg`, packed request buffer headers/requests, and APIs `psp_send_platform_access_msg()`, `psp_ring_platform_doorbell()`, and `psp_check_platform_access_status()`. Integration is low-level firmware IPC; risk is strict packed-wire format and mailbox state errors (`EBUSY`, timeout, recovery) that callers must propagate cleanly.
