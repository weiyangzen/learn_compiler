# Research: sources/bpf-next/include/linux/swait_api.h

Source group: `group-003817-2272506a7e30`
Grouped report: `Docs/researches/groups/group-003817-2272506a7e30_research.md`

## `sources/bpf-next/include/linux/swait_api.h`
- Purpose: compatibility/shim header that just re-exports `swait.h`.
- Important symbols/config: none beyond the include itself.
- Dependencies/integration: lets users include `swait_api.h` instead of the concrete header.
- Risks/study notes: no local logic; any semantic study belongs in `swait.h`.
