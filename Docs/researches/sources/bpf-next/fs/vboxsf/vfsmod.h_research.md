# Research: sources/bpf-next/fs/vboxsf/vfsmod.h

Source group: `group-003682-34429301e140`
Grouped report: `Docs/researches/groups/group-003682-34429301e140_research.md`

## `sources/bpf-next/fs/vboxsf/vfsmod.h`
Purpose: internal header tying the `vboxsf` module together: core structs, constants, macros, and function prototypes across compilation units.

- Important symbols: `VBOXSF_SBI()` and `VBOXSF_I()` cast helpers; `struct vboxsf_options`, `vboxsf_fs_context`, `vboxsf_sbi`, `vboxsf_inode`, `vboxsf_dir_info`, and `vboxsf_dir_buf`; `DIR_BUFFER_SIZE`.
- Dependencies: includes `linux/backing-dev.h`, `linux/idr.h`, and protocol definitions from `shfl_hostintf.h`.
- Integration role: documents module-internal ownership boundaries: `super.c` owns mount/global setup, `file.c` owns handle lifecycle, `utils.c` owns conversion/revalidation, `wrappers.c` owns RPC calls.
- Risks: `struct vboxsf_inode` embeds a VFS inode and stores mutable handle lists; callers must respect its mutex discipline. `vboxsf_sbi`’s IDR and generation logic underpin synthetic inode numbering.
- Study notes: this file is the quickest way to understand module state layout before diving into implementations.
