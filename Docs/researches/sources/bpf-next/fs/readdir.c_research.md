# Research: sources/bpf-next/fs/readdir.c

Source group: `group-003655-eccf9116b28f`
Grouped report: `Docs/researches/groups/group-003655-eccf9116b28f_research.md`

## `sources/bpf-next/fs/readdir.c`
- **Purpose:** Generic directory iteration and `readdir/getdents/getdents64` syscall plumbing, including compat variants and wrapper support for old exclusive iterators.
- **Important symbols/config:** `wrap_directory_iterator`, `iterate_dir`, `verify_dirent_name`, fill callbacks `fillonedir`, `filldir`, `filldir64`, and compat equivalents; syscall entrypoints for old and modern directory reading ABIs.
- **Dependencies:** Depends on `file->f_op->iterate_shared`, inode `i_rwsem`, fsnotify/security permission hooks, and usercopy helpers.
- **Integration role:** Provides the common bridge from filesystem directory iteration callbacks to userspace dirent layouts and syscall semantics.
- **Risks:** User ABI packing is delicate: record alignment, overflow checks on inode numbers, last-entry `d_off` fixup, and soft stopping on signals. `verify_dirent_name` treats malformed names as filesystem corruption (`-EIO`).
- **Study notes:** The key modern path is `iterate_dir()` plus `filldir64()`. `wrap_directory_iterator()` exists specifically for filesystems not converted to shared iteration semantics.
