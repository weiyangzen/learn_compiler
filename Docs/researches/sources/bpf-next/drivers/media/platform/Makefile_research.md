# Research: sources/bpf-next/drivers/media/platform/Makefile

Source group: `group-002178-e6c32a8b4adf`
Grouped report: `Docs/researches/groups/group-002178-e6c32a8b4adf_research.md`

## `sources/bpf-next/drivers/media/platform/Makefile`
- Build manifest for the same subtree; always descends into vendor directories via `obj-y += <vendor>/`.
- Ancillary platform-independent objects are built conditionally from Kconfig: `m2m-deinterlace.o` and `video-mux.o`.
- Integration role is directory ordering and object selection only; it mirrors the alphabetical structure promised by the Kconfig file.
- Risk is organizational rather than runtime: adding a new vendor driver requires keeping Kconfig and Makefile ordering in sync.
