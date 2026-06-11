# Research: sources/bpf-next/arch/s390/kernel/wti.c

Source group: `group-000870-29e81e8cca0e`
Grouped report: `Docs/researches/groups/group-000870-29e81e8cca0e_research.md`

## `sources/bpf-next/arch/s390/kernel/wti.c`
- Support for warning track interruption (WTI), where a high-priority per-CPU thread acknowledges hypervisor warning-track events and temporarily suppresses I/O interrupts.
- Per-CPU `wti_state` holds debug data, pending flag, and the RT worker thread. External interrupt handler `wti_interrupt()` disables I/O interrupts, records current PID/IP, marks pending, and wakes the thread.
- The smpboot thread calls `diag49c(DIAG49C_SUBC_ACK)` to yield/acknowledge; failures are logged into s390dbf and counted.
- Exposes stats via debugfs `wti/stat` and raw debug events via `wti_dbg`.
- Integration role: enabled only when `sclp.has_wti`; registered late with its own IRQ subclass and debugfs.
- Risks/study notes: interrupt masking only touches CR6 I/O bits, not all interrupts; behavior is hypervisor-specific and timing-sensitive.
