# Research: sources/bpf-next/scripts/kconfig/mconf-cfg.sh

Source group: `group-004188-4070d1a51504`
Grouped report: `Docs/researches/groups/group-004188-4070d1a51504_research.md`

## `sources/bpf-next/scripts/kconfig/mconf-cfg.sh`
Purpose: detect usable ncurses headers/libs for the `mconf` frontend. It prefers `${HOSTPKG_CONFIG}` with `ncursesw` or `ncurses`, then falls back to common include paths and finally a preprocessor probe via `${HOSTCC}`. Integration role: generated cflags/libs are consumed by the Kconfig Makefile to build `menuconfig`. Risks/study notes: host-environment dependent probing can choose different ABI variants (`ncursesw` vs `ncurses`), which matters for wide-character support and link consistency.
