# Research: sources/bpf-next/include/linux/cpumask_api.h

Source group: `group-003751-f1979879b43a`
Grouped report: `Docs/researches/groups/group-003751-f1979879b43a_research.md`

## `sources/bpf-next/include/linux/cpumask_api.h`
Compatibility shim that simply includes `cpumask.h`. Its role is include-path stability rather than functionality; no independent logic or risks beyond keeping downstream include expectations intact.
