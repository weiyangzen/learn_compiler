# Research: sources/bpf-next/arch/um/drivers/port.h

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/drivers/port.h`
Purpose: kernel/user interface for telnet-style port channel support.

Important symbols/configuration: APIs for per-port state, waiting for connections, accepting/listening, cleanup, and fd receipt.

Dependencies/integration: implemented across `port_kern.c` and `port_user.c`; used by the `port:` channel backend.

Risks/study notes: the split API mirrors UML’s mixed kernel/user execution model, so call context matters.
