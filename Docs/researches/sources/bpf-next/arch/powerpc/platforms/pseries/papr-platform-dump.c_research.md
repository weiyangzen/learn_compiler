# Research: sources/bpf-next/arch/powerpc/platforms/pseries/papr-platform-dump.c

Source group: `group-000850-6586aa10b45d`
Grouped report: `Docs/researches/groups/group-000850-6586aa10b45d_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/papr-platform-dump.c`
- Purpose: userspace interface for sequence-based RTAS `ibm,platform-dump`.
- Important symbols/config: `struct ibm_platform_dump_params`, `rtas_ibm_platform_dump()`, `papr_platform_dump_create_handle()`, per-handle `read` and invalidate-ioctl handlers, miscdevice `/dev/papr-platform-dump`.
- Dependencies: RTAS work-area API, UAPI `papr-platform-dump.h`, anon-inode FDs, global `platform_dump_list` mutex/list to prevent duplicate retrieval of the same dump tag.
- Integration role: allows concurrent dump retrieval for different dump IDs, but serializes same-ID access; invalidation is a separate ioctl that issues the final NULL-buffer RTAS call after dump completion.
- Risks: handle state machine is strict: reads continue until RTAS returns complete, then userspace must explicitly invalidate; duplicate-ID prevention is process-global and tied to open handles; partial/oversized copy behavior depends on the 4K work-area limit.
- Study notes: `status` starts at an internal sentinel `RTAS_IBM_PLATFORM_DUMP_START`; completed dumps return `0` from read before userspace invalidates them.
