# Research: sources/bpf-next/arch/parisc/include/uapi/asm/posix_types.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/uapi/asm/posix_types.h`
Purpose: PA-RISC additions/overrides for POSIX type definitions.

Important symbols/configuration:
- On non-LP64, defines `__kernel_mode_t` as `unsigned short`.
- Defines `__kernel_ipc_pid_t`, `__kernel_off64_t`, `__kernel_ino64_t`.
- Includes generic posix types.

Dependencies/integration:
- Used transitively by many UAPI structs.

Risks/study notes:
- Width choices here shape layout of IPC, stat, signal, and other exported structs.
