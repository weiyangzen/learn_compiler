# Research: sources/bpf-next/fs/hostfs/hostfs.h

Source group: `group-003593-08727bca860e`
Grouped report: `Docs/researches/groups/group-003593-08727bca860e_research.md`

## `sources/bpf-next/fs/hostfs/hostfs.h`
- Purpose: ABI header shared between kernel-side `hostfs_kern.c` and user-side syscall wrapper code.
- Important symbols: `struct hostfs_timespec`, `struct hostfs_iattr`, `struct hostfs_stat`, and prototypes for all host-side file operations (`stat_file`, `open_file`, `set_attr`, `do_statfs`, etc.).
- Dependencies: UML OS glue (`<os.h>`), generated offsets, host uid/gid/loff_t types.
- Integration role: defines the marshaling format used to shuttle metadata and operations between VFS code and host libc/syscall wrappers.
- Risks/study notes: this is effectively a binary contract. Field sizes (`long long`, `unsigned int`) and flag expectations must remain synchronized across both compilation units.
