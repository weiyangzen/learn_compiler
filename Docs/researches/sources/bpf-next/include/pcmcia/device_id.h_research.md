# Research: sources/bpf-next/include/pcmcia/device_id.h

Source group: `group-003841-c7f766a5d2b3`
Grouped report: `Docs/researches/groups/group-003841-c7f766a5d2b3_research.md`

## `sources/bpf-next/include/pcmcia/device_id.h`

- Purpose: macro helpers for building kernel PCMCIA device-ID match table entries.
- Important symbols/configuration: large family of `PCMCIA_DEVICE_*`, `PCMCIA_MFC_DEVICE_*`, `PCMCIA_PFC_DEVICE_*`, and fake-CIS variants encoding combinations of match flags, manufacturer/card IDs, product strings/hashes, function/device numbers, and CIS override file names.
- Dependencies: kernel-only consumers of the PCMCIA device ID struct and its `PCMCIA_DEV_ID_MATCH_*` flags.
- Integration role: reduces boilerplate and standardizes match-table initialization in PCMCIA drivers.
- Risks/study notes: these are pure initializer macros, so correctness depends on the underlying struct field names and flag meanings staying stable; hashes and strings must correspond exactly to CIS content for matching to work.
