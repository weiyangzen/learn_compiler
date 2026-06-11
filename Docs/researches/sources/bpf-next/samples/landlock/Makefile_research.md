# Research: sources/bpf-next/samples/landlock/Makefile

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/landlock/Makefile`
- Purpose: build wrapper for the `sandboxer` userspace sample.
- Key config: `userprogs-always-y := sandboxer`, includes `usr/include`, and forwards `all`/`clean` back to the top-level kernel build.
- Integration: standalone userspace tool built via the samples framework.
