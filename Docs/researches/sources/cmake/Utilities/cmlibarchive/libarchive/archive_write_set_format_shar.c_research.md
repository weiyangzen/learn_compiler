# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_set_format_shar.c

## Purpose

This file implements two shell-archive writers: base `shar`, which reconstructs text files through `sed`, and `shar dump`, which uses uuencoding so binary payloads can be embedded in a shell script. The output is not a conventional binary archive; it is a generated shell program that recreates files, directories, links, and some metadata when executed.

## Important APIs/Data Structures

- `struct shar`: persistent writer state with mode flags (`dump`, `wrote_header`), active `archive_entry`, directory memoization via `last_dir`, uuencode staging buffer `outbuff`, and expandable script buffers `work` and `quoted_name`.
- `shar_quote()`: shell-escapes pathnames, user/group names, and link targets for safe script emission.
- `archive_write_set_format_shar()` and `archive_write_set_format_shar_dump()`: install the text or uuencode data paths.
- `archive_write_shar_header()`: clones the current entry, emits setup shell commands, and prepares a data heredoc when needed.
- `archive_write_shar_data_sed()` / `archive_write_shar_data_uuencode()`: encode regular-file bodies into shell-safe form.
- `archive_write_shar_finish_entry()`: closes heredocs, flushes uuencode tail state, and emits chmod/chown/chflags fixups in dump mode.
- `archive_write_shar_close()`: emits the final `exit` and disables last-block padding.

## Control Flow

1. `archive_write_set_format_shar()` allocates state, initializes string buffers, and installs the base `sed` encoder. `archive_write_set_format_shar_dump()` reuses that setup and switches the data callback to uuencode mode.
2. `archive_write_shar_header()` writes the shell preamble once, clones the current `archive_entry`, normalizes file-size expectations for non-regular objects, and emits commands for directories, links, device nodes, FIFOs, or regular-file extraction.
3. For regular files with contents, the header path opens a heredoc:
   - base mode uses `sed 's/^X//'`
   - dump mode uses `uudecode -p` plus a `begin <mode>` line
4. Data callbacks append encoded content to `work`, flushing to `__archive_write_output()` when buffers grow large.
5. `archive_write_shar_finish_entry()` closes the active heredoc and, in dump mode, emits metadata restoration commands for mode, owner, and flags.
6. `archive_write_shar_close()` appends `exit`, flushes the final script, and calls `archive_write_set_bytes_in_last_block(&a->archive, 1)` so the shell script is not padded.
7. `archive_write_shar_free()` releases the cloned entry, cached directory string, and buffers.

## Dependencies

- libarchive core write interfaces from `archive.h`, `archive_entry.h`, `archive_private.h`, `archive_write_private.h`
- internal file-type rejection helper from `archive_write_set_format_private.h`
- libc string and allocation support

## Integration Points

- Uses `archive_entry_clone()` to preserve entry metadata until `finish_entry`, because metadata restoration commands are deferred until after body emission.
- Translates archive metadata into shell commands such as `mkdir -p`, `ln -f`, `ln -fs`, `mkfifo`, `mknod`, `chmod`, `chown`, and `chflags`.
- Flushes script fragments through `__archive_write_output()` instead of writing line-by-line, which keeps the standard archive writer backend abstraction intact.
- Switches `archive_format` between `ARCHIVE_FORMAT_SHAR_BASE` and `ARCHIVE_FORMAT_SHAR_DUMP` so callers can detect which script dialect is active.

## Risks

- The output trusts a shell runtime and external utilities like `sed`, `uudecode`, `mkdir`, `mknod`, and `chflags`, so portability is much weaker than for binary archive formats.
- Quoting is carefully handled but still security-sensitive because the archive is executable shell source.
- Directory mode restoration is explicitly incomplete; comments note that some directory fixups should really be deferred to end of archive.
- Base `shar` is unsuitable for arbitrary binary input; only `shar dump` handles binary payloads safely.
- ACL restoration is noted as TODO, so the dump variant still drops some metadata classes.

## Test/Build Signals

- Functional signals differ by mode: base `shar` should prefix lines with `X` and close with `SHAR_END`, while dump mode should generate valid uuencoded blocks ending with `` `\nend\n ``.
- Symlink, hardlink, FIFO, block-device, and character-device entry paths are all explicit and should be exercised separately.
- Close-time behavior matters: archives that wrote no header must not emit a dangling `exit`.
- Build-time complexity is moderate but has no optional crypto or charset branches; most variation is runtime behavior by entry type and `dump` mode.
