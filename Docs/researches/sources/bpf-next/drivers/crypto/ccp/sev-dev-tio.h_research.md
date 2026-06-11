# Research: sources/bpf-next/drivers/crypto/ccp/sev-dev-tio.h

Source group: `group-001230-c37028e7b025`
Grouped report: `Docs/researches/groups/group-001230-c37028e7b025_research.md`

## `sources/bpf-next/drivers/crypto/ccp/sev-dev-tio.h`
- Purpose: SEV-TIO internal ABI/types shared between the TIO command layer and the generic PCI TSM integration.
- Important symbols: `struct sla_addr_t` bitfield encoding, `struct tsm_spdm`, `struct tsm_dsm_tio`, `struct tio_dsm`, SPDM data-object IDs/header, and `struct sev_tio_status` returned by `TIO_STATUS`.
- Dependencies/integration: used by both `sev-dev-tio.c` and `sev-dev-tsm.c`; pulls in PCI TSM/IDE and UAPI SEV definitions.
- Risks: packed bitfields in `sla_addr_t` are ABI-critical; any compiler/layout mismatch would be catastrophic.
- Study notes: the status structure documents firmware-advertised buffer size ranges, which drive most allocations in the TIO path.
