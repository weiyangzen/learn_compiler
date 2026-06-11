# Research: sources/bpf-next/include/uapi/asm-generic/Kbuild

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/uapi/asm-generic/Kbuild`
- Purpose: declares mandatory generic UAPI `asm/` headers for header export/installation.
- Important symbols/config: `mandatory-y += ...` list covers core ABI headers like `fcntl.h`, `ioctl.h`, `signal.h`, `socket.h`, `types.h`, and `unistd.h`.
- Dependencies/integration: used by the kernel header export system, especially for architectures reusing asm-generic UAPI.
- Risks/study notes: missing or misordered entries affect userspace header completeness, not runtime kernel behavior.
