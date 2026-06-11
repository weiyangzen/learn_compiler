# Research: sources/bpf-next/arch/mips/include/asm/socket.h

Source group: `group-000784-e89c51c8c4ed`
Grouped report: `Docs/researches/groups/group-000784-e89c51c8c4ed_research.md`

## `sources/bpf-next/arch/mips/include/asm/socket.h`
- Purpose: MIPS override of socket type enumeration for binary compatibility.
- Important symbols: arch-local `enum sock_type` plus `ARCH_HAS_SOCKET_TYPES`.
- Integration: ensures MIPS userspace ABI matches expected numeric socket-type values even if the generic kernel enum differs.
- Risks/study notes: ABI header by design; values must remain stable. The explicit override is why this file exists despite a generic Linux definition.
