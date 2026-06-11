# Research: sources/bpf-next/drivers/xen/xenfs/Makefile

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/drivers/xen/xenfs/Makefile`
- Purpose: builds `xenfs.o` from `super.o`, with Dom0-only `xenstored.o` and optional `xensyms.o` gated by `CONFIG_XEN_DOM0` / `CONFIG_XEN_SYMS`.
- Dependencies/integration: `CONFIG_XENFS` is the top-level switch; object composition shows the filesystem is a thin shell exposing Xen control files, with extra interfaces only in privileged builds. Study note: manifest order here mirrors runtime surface area.
