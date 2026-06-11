# Research: sources/bpf-next/drivers/iio/addac/Makefile

Source group: `group-001938-ae628ffcd70a`
Grouped report: `Docs/researches/groups/group-001938-ae628ffcd70a_research.md`

## `sources/bpf-next/drivers/iio/addac/Makefile`
- Purpose: build glue for ADDAC drivers.
- Important symbols/config: object selection lines for `ad74115.o`, `ad74413r.o`, and `stx104.o`.
- Dependencies: corresponding `CONFIG_*` symbols from the local Kconfig.
- Integration role: ties each enabled driver into the IIO ADDAC subtree build.
- Risks: none beyond keeping Kconfig/Makefile lists synchronized.
- Study notes: alphabetized ordering is explicitly enforced by comment.
