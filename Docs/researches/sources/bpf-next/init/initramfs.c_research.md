# Research: sources/bpf-next/init/initramfs.c

Source group: `group-003893-b369c7810bfa`
Grouped report: `Docs/researches/groups/group-003893-b369c7810bfa_research.md`

## `sources/bpf-next/init/initramfs.c`
- Purpose: kernel early-boot initramfs/initrd loader. It parses `newc`/`crc` cpio archives, optionally decompresses them, creates files/dirs/devnodes/symlinks in rootfs, and manages built-in initramfs plus external initrd lifetime.
- Important symbols: `unpack_to_rootfs()`, FSM states (`Start`..`Reset`), `parse_header()`, `do_name()/do_copy()/do_symlink()`, hardlink table via `find_link()/free_hash()`, checksum tracking via `csum_present/io_csum`, async boot integration via `populate_rootfs()` and `wait_for_initramfs()`.
- Dependencies/integration: uses kernel decompressor dispatch (`decompress_method`), init-time VFS/syscall wrappers (`init_mkdir`, `init_link`, `init_unlink`, `filp_open`, `vfs_*`), memblock/initrd globals, async initcalls, security hook `security_initramfs_populated()`, and optional sysfs exposure of retained initrd.
- Risks/study notes: strong input validation around `name_len`, NUL-terminated names, and checksum mismatch; notable edge handling for archives lacking `TRAILER!!!`, oversized names, hardlinks, preserved mtimes, crashkernel overlap, and mixed compressed/uncompressed segments.
