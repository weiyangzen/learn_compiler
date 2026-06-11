# Research: sources/bpf-next/arch/um/drivers/mconsole.h

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/drivers/mconsole.h`
Purpose: wire protocol and handler interface for UML’s management console.

Important symbols/configuration: packet structs `mconsole_request`, `mconsole_reply`, `mconsole_notify`; `MCONSOLE_MAGIC`, `MCONSOLE_MAX_DATA`, `MCONSOLE_VERSION`; command registration types `mconsole_command`, `mc_request`, and `enum mc_context`.

Dependencies/integration: shared between `mconsole_kern.c` and `mconsole_user.c`, and referenced by drivers that expose mconsole devices.

Risks/study notes: payload size is fixed at 512 bytes per packet, so replies must chunk. Protocol versioning is explicit and older version-0 clients are rejected in user code.
