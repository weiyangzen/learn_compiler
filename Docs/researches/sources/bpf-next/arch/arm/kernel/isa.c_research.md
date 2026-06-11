# Research: sources/bpf-next/arch/arm/kernel/isa.c

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/isa.c`
- Purpose: records ISA memory/port translation parameters and publishes them through sysctl for legacy ISA emulation/userspace access.
- Important symbols/config: `register_isa_ports()`, globals `isa_membase`, `isa_portbase`, `isa_portshift`, sysctl table under `"bus/isa"`.
- Dependencies: sysctl registration and generic I/O definitions.
- Integration role: machine code can call `register_isa_ports()` during init to expose ISA mapping characteristics to userspace tooling.
- Risks: read-only sysctls only reflect values set once; no unregister path shown.
- Study notes: this file is tiny but ABI-facing because glibc-style ISA access emulation depends on these values.
