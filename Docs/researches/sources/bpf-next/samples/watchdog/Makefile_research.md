# Research: sources/bpf-next/samples/watchdog/Makefile

Source group: `group-004182-4908becf8cad`
Grouped report: `Docs/researches/groups/group-004182-4908becf8cad_research.md`

## `sources/bpf-next/samples/watchdog/Makefile`
- Purpose: builds the `watchdog-simple` userspace sample.
- Important configuration: single `userprogs-always-y += watchdog-simple` target.
- Dependencies/integration: uses standard samples userspace build rules only.
- Risks/study notes: no special include flags; extremely simple sample.
