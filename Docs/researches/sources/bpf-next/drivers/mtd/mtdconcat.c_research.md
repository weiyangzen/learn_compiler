# Research: sources/bpf-next/drivers/mtd/mtdconcat.c

Source group: `group-002333-da3e6454fa68`
Grouped report: `Docs/researches/groups/group-002333-da3e6454fa68_research.md`

## `sources/bpf-next/drivers/mtd/mtdconcat.c`
- Purpose: generic concatenation layer that turns multiple compatible MTDs into one larger virtual MTD with pass-through operations.
- Key symbols/config: `mtd_concat_create()` validates type/flags/OOB compatibility, sums sizes, picks callbacks from subdevice masters, and synthesizes erase-region metadata; read/write/OOB/erase/lock/badblock ops split a request across subdevices by translated offsets.
- Dependencies/integration/risk: consumed both by board map drivers and `mtd_virt_concat.c`; depends on generic MTD APIs only and leaves final device registration to the caller. Study note: erase-region construction is the trickiest part because it must merge uniform and variable erase layouts without losing alignment information.
