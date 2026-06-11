# Research: sources/bpf-next/drivers/pnp/pnpbios/pnpbios.h

Source group: `group-003098-0dba151fa47d`
Grouped report: `Docs/researches/groups/group-003098-0dba151fa47d_research.md`

## `sources/bpf-next/drivers/pnp/pnpbios/pnpbios.h`
Purpose: shared local ABI for the PnP BIOS backend. Important content: BIOS status codes, dock/event/message enums, node/install structs, dynamic/static mode flags, and inter-file prototypes for BIOS calls, parsing, and proc helpers. Integration role: common contract across `bioscalls.c`, `core.c`, `proc.c`, and `rsparser.c`.
