# Research: sources/bpf-next/arch/parisc/include/uapi/asm/socket.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/uapi/asm/socket.h`
Purpose: PA-RISC socket option UAPI.

Important symbols/configuration:
- Defines `SOL_SOCKET` and many `SO_*` / `SCM_*` values.
- Provides time32/time64-sensitive remapping for timestamp/timeo options in userspace based on bitness/type sizes.

Dependencies/integration:
- Includes `asm/sockios.h` and POSIX types.

Risks/study notes:
- The conditional macros for old/new timestamp/timeo options are ABI-compat logic; easy area for libc/kernel mismatch.
