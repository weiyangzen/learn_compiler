# Research: sources/bpf-next/drivers/net/arcnet/Makefile

Source group: `group-002351-f113dbe56b93`
Grouped report: `Docs/researches/groups/group-002351-f113dbe56b93_research.md`

## `sources/bpf-next/drivers/net/arcnet/Makefile`
- **Purpose:** Build manifest for ARCNET core, protocol encapsulations, and hardware-specific backends.
- **Important symbols:** `arcnet.o` is built by `CONFIG_ARCNET`; protocol modules include `rfc1201.o`, `rfc1051.o`, `arc-rawmode.o`, `capmode.o`; chipset drivers build separately.
- **Dependencies/integration:** The ARCNET subsystem is modularized around a shared core plus loadable protocol drivers that register into core maps at init.
- **Risks:** Protocol support can be absent even if hardware core is present, leaving only the null protocol behavior until another module is loaded.
- **Study notes:** Build split mirrors the runtime `ArcProto` plugin model.
