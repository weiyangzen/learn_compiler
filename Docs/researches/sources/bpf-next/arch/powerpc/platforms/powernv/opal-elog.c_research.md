# Research: sources/bpf-next/arch/powerpc/platforms/powernv/opal-elog.c

Source group: `group-000846-0371127538d5`
Grouped report: `Docs/researches/groups/group-000846-0371127538d5_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-elog.c`
- Purpose: Similar sysfs export path for OPAL error logs (`elog`) with read-on-demand raw payload retrieval and explicit acknowledgment.
- Important symbols/config: `elog_obj`, attributes (`id`, `type`, `acknowledge`), `raw_attr_read()`, `create_elog_obj()`, `elog_event()`, and `opal_elog_init()`.
- Dependencies/integration: uses OPAL error-log APIs (`opal_get_elog_size`, `opal_read_elog`, `opal_send_ack_elog`, `opal_resend_pending_logs`), kset/sysfs binary files, and OPAL event IRQ registration.
- Risks/study notes: logs are limited to `OPAL_MAX_ERRLOG_SIZE` (`16KB`) and are cached in kernel memory once read. Like `opal-dump.c`, it contains a careful kobject/bin-file reference pattern to avoid use-after-free during fast userspace acknowledge.
