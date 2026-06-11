# Research: sources/bpf-next/arch/x86/kernel/cpu/mce/dev-mcelog.c

Source group: `group-000925-303a7acfca65`
Grouped report: `Docs/researches/groups/group-000925-303a7acfca65_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/mce/dev-mcelog.c`
- Purpose: legacy `/dev/mcelog` character device and trigger helper for userspace consumption of logged MCE records.
- Important symbols: notifier `dev_mcelog_nb`, `mce_work_trigger()`, sysfs attribute `trigger`, file ops `mce_chrdev_*`, `__mce_read_apei()`, and in-memory `struct mce_log_buffer *mcelog`.
- Dependencies/config: enabled by `CONFIG_X86_MCELOG_LEGACY`; interacts with the global MCE decoder chain, optional APEI ERST record retrieval, miscdevice registration, and optional injector notifier chain for writes.
- Integration role: receives decoded/logged records from the notifier chain, stores them in a bounded userspace-visible buffer, exposes polling/read/ioctl semantics, and optionally launches a configured userspace helper.
- Risks/study notes: buffer is fixed-size and drops new entries on overflow; reads require a full-buffer-sized userspace request and clear the buffer after copy; writes are privileged and used for software/hardware injection via notifier fanout.
