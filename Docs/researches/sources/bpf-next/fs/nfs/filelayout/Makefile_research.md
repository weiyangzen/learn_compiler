# Research: sources/bpf-next/fs/nfs/filelayout/Makefile

Source group: `group-003609-b6f73367f036`
Grouped report: `Docs/researches/groups/group-003609-b6f73367f036_research.md`

## `sources/bpf-next/fs/nfs/filelayout/Makefile`
- Purpose: Kbuild glue for the NFSv4.1 pNFS file layout driver module.
- Important configuration: builds `nfs_layout_nfsv41_files.o` when `CONFIG_PNFS_FILE_LAYOUT` is enabled.
- Composition: the module is linked from `filelayout.o` and `filelayoutdev.o`.
- Integration role: this is the build boundary that separates the file-layout driver from the rest of `fs/nfs`.
- Study notes: useful for locating the implementation split between layout policy/I/O (`filelayout.c`) and device decoding/DS selection (`filelayoutdev.c`).
