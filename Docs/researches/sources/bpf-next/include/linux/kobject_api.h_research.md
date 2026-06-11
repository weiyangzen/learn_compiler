# Research: sources/bpf-next/include/linux/kobject_api.h

Source group: `group-003769-7e89119b433d`
Grouped report: `Docs/researches/groups/group-003769-7e89119b433d_research.md`

## `sources/bpf-next/include/linux/kobject_api.h`
- Purpose: compatibility/convenience wrapper that just includes `kobject.h`.
- Integration role: allows code to include a stable API-facing name without repeating the longer core header path.
- Risks/study notes: no independent logic; any semantic study belongs in `kobject.h`.
