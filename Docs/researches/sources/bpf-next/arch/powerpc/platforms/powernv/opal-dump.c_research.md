# Research: sources/bpf-next/arch/powerpc/platforms/powernv/opal-dump.c

Source group: `group-000846-0371127538d5`
Grouped report: `Docs/researches/groups/group-000846-0371127538d5_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-dump.c`
- Purpose: Userspace-facing interface for OPAL platform dumps, exposing dump metadata and payloads as dynamically created sysfs objects plus an initiation control.
- Important symbols/config: `dump_obj`, object attributes (`id`, `type`, `acknowledge`), `dump_attr_read()`, `create_dump_obj()`, `process_dump()` IRQ thread, and top-level `initiate_dump`.
- Dependencies/integration: uses OPAL dump APIs (`opal_dump_info*`, `opal_dump_read`, `opal_dump_ack`, `opal_dump_init`, `opal_dump_resend_notification`), SG list helpers for vmalloc buffers, ksets/sysfs binary attributes, and OPAL dump-available events.
- Risks/study notes: payloads are cached after first successful read because firmware cannot re-fetch arbitrarily; partial reads are surfaced as `-EIO` and expected to be retried from userspace. The kobject reference dance around `kobject_uevent()` is an important race fix.
