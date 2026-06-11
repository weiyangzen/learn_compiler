# Research: sources/bpf-next/samples/check-exec/Makefile

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/check-exec/Makefile`
- Purpose: Kbuild fragment for the `check-exec` userspace samples.
- Key pieces: builds `inc` and `set-exec`; adds `usr/include` to compile flags; provides convenience `all` and `clean` phony targets that recurse into the top-level kernel build.
- Integration/risk/study notes: this is pure build plumbing; unlike the cgroup Makefile, it also exposes local `all`/`clean` entry points for direct use under `samples/check-exec/`.
