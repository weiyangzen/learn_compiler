# Research: sources/bpf-next/net/nfc/nci/lib.c

Source group: `group-004119-c226849b3474`
Grouped report: `Docs/researches/groups/group-004119-c226849b3474_research.md`

## `sources/bpf-next/net/nfc/nci/lib.c`
- Purpose: translation of NCI status codes into Linux errno values.
- Important symbols: `nci_to_errno()`.
- Dependencies: public NCI status constants from `<net/nfc/nci.h>`.
- Integration role: shared utility used by request completion and data/error handling across the NCI subsystem.
- Risks: unknown/default failures map to `-ENOSYS`, which is semantically rough but consistent with “generic controller failure” fallback in this file.
- Study notes: small but central; many request paths complete with raw NCI status and rely on this mapping later.
