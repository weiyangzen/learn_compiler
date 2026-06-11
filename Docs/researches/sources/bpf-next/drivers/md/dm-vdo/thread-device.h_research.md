# Research: sources/bpf-next/drivers/md/dm-vdo/thread-device.h

Source group: `group-002090-a809c4b5107b`
Grouped report: `Docs/researches/groups/group-002090-a809c4b5107b_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/thread-device.h`
- Purpose: public declarations for device-id thread registration helpers.
- Key symbols/configuration: registration, unregistration, lookup, and registry initialization prototypes.
- Dependencies/integration: thin API layer over the generic registry.
- Risks/study notes: no extra policy here; behavior is defined by `thread-registry.c`.
