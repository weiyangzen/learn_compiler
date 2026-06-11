# Research: sources/bpf-next/drivers/tc/Makefile

Source group: `group-003360-44bf9d4a414e`
Grouped report: `Docs/researches/groups/group-003360-44bf9d4a414e_research.md`

## `sources/bpf-next/drivers/tc/Makefile`
- Purpose: build recipe for TURBOchannel bus support.
- Important symbols/config: builds `tc.o` and `tc-driver.o` under `CONFIG_TC`.
- Dependencies: splits bus core from driver-registration helpers.
- Integration role: shows the bus subsystem has a small two-file implementation.
- Risks: none.
- Study notes: use it to locate TC bus discovery vs generic driver APIs.
