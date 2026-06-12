# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_disk_entry_from_file.c

## Purpose
This file populates an `archive_entry` with metadata gathered from a live filesystem object. It is the metadata-enrichment step used by `archive_read_disk` after the tree walker selects a pathname.

## Important APIs / Data Structures
- `archive_read_disk_entry_from_file(struct archive *, struct archive_entry *, int fd, const struct stat *st)`: the main metadata collection routine.
- `archive_read_disk_entry_setup_path()`: resolves the effective access path and may open a descriptor relative to the current tree directory.
- Optional metadata helpers include `archive_read_disk_entry_setup_acls()`, `setup_xattrs()`, `setup_mac_metadata()`, and `setup_sparse()`.
- The file operates on `struct archive_read_disk` from `archive_read_disk_private.h` and enriches `struct archive_entry`.

## Control Flow
- `archive_read_disk_entry_from_file()` validates the disk reader object, resolves the source path, and ensures a usable `struct stat` exists by preferring `fstat`, then `lstat`, then `stat` depending on the descriptor and symlink-following mode.
- If the reader is not currently tree-backed, it copies the raw stat payload into the entry immediately with `archive_entry_copy_stat()`.
- It then resolves textual owner names with `archive_read_disk_uname()` and `archive_read_disk_gname()`.
- Platform-specific file flags are collected either directly from `st_flags` on FreeBSD-like systems or via Linux `ioctl(FS_IOC_GETFLAGS/EXT2_IOC_GETFLAGS)` after opening the file if necessary.
- For symlinks it allocates a buffer sized from `st_size`, reads the link target via `readlink`/`readlinkat`, and stores it with `archive_entry_set_symlink()`.
- Optional metadata phases run next, guarded by `a->flags`:
  - ACLs through `archive_read_disk_entry_setup_acls()`
  - extended attributes through `setup_xattrs()`
  - AppleDouble metadata through `setup_mac_metadata()`
  - sparse mapping through `setup_sparse()`
- If this function opened the descriptor internally, it closes it before returning the most severe status observed.

## Dependencies
- Heavy platform dependence: `stat`/`lstat`/`fstat`, `readlink`, Linux ext2/ioctl flags, xattr APIs for Linux/Darwin/AIX/FreeBSD, Apple `copyfile()`, sparse FIEMAP/SEEK_HOLE probing, and optional ACL support.
- Uses `archive.h`, `archive_entry.h`, `archive_private.h`, and `archive_read_disk_private.h`.
- Relies on private lookup helpers such as `archive_read_disk_uname()` and `archive_read_disk_gname()` implemented in the platform disk-reader units.

## Integration Points
- Called by `archive_read_disk_posix.c` and potentially other disk-reader implementations after traversal has chosen an entry.
- Reads behavior flags from `struct archive_read_disk`, so it respects choices made by `archive_read_disk_set_behavior()` and symlink-mode setters.
- Populates sparse entries that are later consumed by disk-reader `archive_read_data_block()` implementations and by archive formats that preserve sparse layout.

## Risks
- The file is highly conditional by platform macros, so behavior differs substantially across operating systems and build configurations.
- Many metadata paths degrade warnings rather than fatal errors; callers must preserve and inspect warning returns if they care about complete metadata fidelity.
- The symlink buffer sizing trusts `st_size`, but still has to handle filesystems that report unusual link lengths.
- Sparse probing and xattr enumeration may require opening files, which adds race windows and permission-sensitive failure modes.
- Apple metadata extraction uses temporary files and extra I/O, increasing complexity and failure surface.

## Test / Build Signals
- Compile-time feature macros are effectively build signals here: ACL, xattr, copyfile, FIEMAP, and SEEK_HOLE support all change compiled behavior.
- The function returns a merged severity from several metadata substeps, so tests should cover mixed-success scenarios where enrichment partially succeeds.
- Good regression coverage would include symlinks, files with xattrs, sparse regular files, and systems where optional metadata APIs are unavailable or return `ENOTSUP`.
