# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_disk_posix.c

## Purpose
This file is the main POSIX-style implementation of `archive_write_disk`, which extracts archive entries onto the filesystem. It owns object creation, path cleanup, secure symlink handling, data writes, metadata restoration, deferred directory fixups, and Apple/HFS-specific special cases.

## Important APIs/Data Structures
- Core object: `struct archive_write_disk`, which stores extraction flags, lookup callbacks, current entry state, pathname buffers, file descriptor state, deferred fixup state, and Apple compression buffers.
- Deferred metadata node: `struct fixup_entry`, used to remember directory and special-case metadata that must be restored after file extraction completes.
- Vtable entry points: `_archive_write_disk_header`, `_archive_write_disk_data`, `_archive_write_disk_data_block`, `_archive_write_disk_finish_entry`, `_archive_write_disk_close`, `_archive_write_disk_free`, `_archive_write_disk_filter_bytes`.
- Public constructors/configuration: `archive_write_disk_new`, `archive_write_disk_set_options`, `archive_write_disk_set_skip_file`, `archive_write_disk_set_group_lookup`, `archive_write_disk_set_user_lookup`, `archive_write_disk_gid`, `archive_write_disk_uid`.
- Critical helpers visible in the scanned sections: `restore_entry`, `create_filesystem_object`, `create_parent_dir`, `create_dir`, `set_ownership`, `set_times`, `set_times_from_entry`, `set_mode`, `set_fflags`, `sort_dir_list`, `new_fixup`, `current_fixup`, `close_file_descriptor`.
- Extraction workflow bitmask: `TODO_*` flags such as `TODO_MODE`, `TODO_OWNER`, `TODO_TIMES`, `TODO_ACLS`, `TODO_XATTR`, `TODO_FFLAGS`, `TODO_MAC_METADATA`, and `TODO_HFS_COMPRESSION`.

## Control Flow
`archive_write_disk_new()` allocates the writer object, installs the archive vtable, snapshots the process umask and effective UID, and initializes path buffers. `_archive_write_disk_header()` finishes any previous entry, clones the new `archive_entry`, normalizes the pathname, computes the `TODO_*` worklist from extraction flags and entry metadata, optionally enforces secure-symlink and deep-path logic, and calls `restore_entry()`. `restore_entry()` handles overwrite policy, parent-directory creation, safe-write temp files, collisions with existing files or directories, skip-file protection, and the initial filesystem-object creation. Once the object exists, `_archive_write_disk_data()` and `_archive_write_disk_data_block()` write payload bytes through `write_data_block()` or HFS-specific data handlers while tracking offsets and truncation conditions. `_archive_write_disk_finish_entry()` pads or truncates the file to the recorded size, resolves UID/GID through installed lookup callbacks, restores ownership, xattrs, mode, file flags, timestamps, Mac metadata, and ACLs in a carefully chosen order, then closes/renames any temporary file. Some directory-oriented metadata is deferred into `fixup_entry` records rather than applied immediately. `_archive_write_disk_close()` sorts the fixup list depth-first, reopens each path carefully without following symlinks, verifies file type, and applies deferred times, modes, ACLs, flags, and Mac metadata before freeing the fixup nodes. `_archive_write_disk_free()` closes the writer, unregisters lookup callbacks, releases strings, entries, Apple compression state, and the archive object itself.

## Dependencies
- Heavy POSIX surface area: `open`, `mkdir`, `unlink`, `rmdir`, `chmod`/`fchmod`/`lchmod`, `chown` variants, `utimensat`/`futimens`/`utimes`/`utime`, `stat`/`lstat`, `lseek`, `write`, `rename`, `chdir`/`fchdir`, and many platform-specific headers.
- Optional metadata subsystems: ACLs, xattrs, BSD/Linux file flags, Mac quarantine and HFS compression, zlib-backed decmpfs handling.
- Libarchive internals: archive entries, ACL utilities, endian helpers, error reporting, and the internal ACL declaration from `archive_write_disk_private.h`.
- Ownership lookup integration depends on callbacks installed by this file or by `archive_write_disk_set_standard_lookup.c`.

## Integration Points
- This is the sink-side counterpart to archive readers and format parsers: callers feed `archive_entry` headers and payload bytes into this vtable.
- The file delegates UID/GID name resolution to configurable callbacks, so policy can come from the standard lookup module or user code.
- Deferred ACL application crosses translation units through `archive_write_disk_set_acls(...)`.
- Safe writes, skip-file protection, secure symlink handling, and deferred fixups make this file the policy hub for extraction semantics, not just raw filesystem I/O.

## Risks
- The file is highly stateful and platform-conditional; correctness depends on many `#ifdef` branches and ordering constraints among metadata operations.
- Security-sensitive behavior is concentrated here: path cleanup, symlink checks, overwrite policy, and temp-file replacement all need to avoid races and traversal bugs.
- Deferred fixups intentionally leave a window where directory permissions or file flags are looser than their final values.
- Metadata restoration order is subtle: for example, xattrs may need to run before or after mode changes depending on privilege level, and ACLs are delayed until after timestamps.
- Apple/HFS compression and Mac metadata support add large specialized branches whose failure modes differ from generic POSIX extraction.

## Test/Build Signals
- Build signal: this file is enabled only for non-Windows or Cygwin-style builds and contains many optional code paths gated by platform feature macros.
- API signal: the archive vtable exposes the complete writer lifecycle, so integration tests should cover header, streamed data, block data, finish-entry, close, and free behavior.
- Behavioral signal: overwrite flags, secure-symlink flags, safe writes, deferred directory metadata, UID/GID lookup callbacks, and skip-file protection are all observable policies worth dedicated tests.
- Maintenance signal: the numerous TODO comments and conditional metadata paths indicate that regression testing must include both common extraction flows and platform-specific restoration cases.
