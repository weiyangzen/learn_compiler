# Research: sources/bpf-next/arch/s390/kernel/diag/diag_misc.c

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/kernel/diag/diag_misc.c`
- Registers `/dev/diag` as a misc device and dispatches supported ioctl commands to the DIAG 0x324 and 0x310 backends.
- Dependencies are the UAPI ioctl numbers and `diag_ioctl.h`; integration role is the only userspace entrypoint shown for these new DIAG services. Device mode is read-only (`0444`), so access control is intentionally narrow.
