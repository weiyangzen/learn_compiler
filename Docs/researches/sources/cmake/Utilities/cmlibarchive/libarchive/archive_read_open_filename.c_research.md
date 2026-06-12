# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_open_filename.c

## Purpose
This file is the filename-based archive reader frontend. It accepts one or more pathnames, opens them lazily as callback datasets, detects disk-like versus stream-like inputs, and exposes a read/seek/skip/switch interface to the core archive reader.

## Important APIs/data structures
- `struct read_file_data` stores an open descriptor, buffer, block size, file mode, known size, `use_lseek` capability, and the encoded filename in either multibyte or wide-character form.
- `archive_read_open_filename()`, `archive_read_open_filenames()`, and Windows-facing `*_w` variants build callback datasets by allocating one `read_file_data` per source and appending them through `archive_read_append_callback_data()`.
- `file_open()` performs the actual open, `fstat`, input-type probing, block-size tuning, and buffer allocation.
- `file_read()` performs retry-on-`EINTR` reads into the adapter buffer.
- `file_skip_lseek()` and `file_seek()` provide native seek support when the input is recognized as disk-like.
- `file_switch()` closes the current dataset state and opens the next one, enabling multi-file logical streams.
- `file_close2()` contains the nuanced close policy, including draining pipes/sockets before closing to avoid upsetting producers.

## Control flow
1. Public `archive_read_open_*filename*` entry points normalize single names into null-terminated filename arrays.
2. Each filename becomes a `read_file_data` dataset node with mode `FNT_STDIN`, `FNT_MBS`, or `FNT_WCS`.
3. The function installs open/read/skip/close/switch/seek callbacks and hands control to `archive_read_open1()`.
4. `file_open()` opens stdin or the named path, stats it, detects regular files and some BSD/Linux block devices as disk-like, enlarges block size to a power-of-two hint for such devices, and allocates the transfer buffer.
5. Reads flow through `file_read()`. Fast skips use `file_skip_lseek()` until a failure disables that optimization.
6. When the client switches datasets or closes the archive, `file_close2()` drains non-file inputs if needed, closes named descriptors, and frees buffers.

## Dependencies
- POSIX and platform file APIs: `open`, `read`, `close`, `lseek`, `ioctl`, `_wopen`, and Windows path helpers.
- `archive_platform_stat.h`, `archive_private.h`, and `archive_string.h` for stat portability, callback registration, and wide-to-multibyte conversion.
- OS-specific device probing via `DIOCGMEDIASIZE`, `DIOCGDINFO`, `DIOCGPART`, or Linux `lseek` heuristics.

## Integration points
- This is the main bridge from filename-oriented public APIs into the internal callback-based reader core.
- `archive_read_extract_set_skip_file()` is wired for regular files so extraction logic can avoid self-overwrite.
- Dataset switching implies integration with the archive read client abstraction in `archive_read_private.h`, not just a single descriptor.

## Risks
- Device classification is heuristic and platform-specific; misclassification changes performance characteristics and may affect skip/seek correctness on unusual devices.
- `file_seek()` does not honor `use_lseek`; direct seeks may still be attempted on descriptors where skip optimization was disabled.
- The close path deliberately drains pipes and sockets, which is practical for producer coordination but can block if upstream behaves badly.
- Wide-character path handling diverges sharply across Windows and non-Windows builds, so encoding edge cases depend on `archive_string_append_from_wcs()`.
- There are explicit TODOs for tape-specific skipping and read alignment after seeks, signaling known incompleteness.

## Test/build signals
- Build shape changes with `_WIN32`, `__CYGWIN__`, BSD/Linux device headers, and `O_CLOEXEC` availability.
- Useful validation signals are stdin handling, multi-file switching, wide-path opens, regular-file seek/skip acceleration, and close-time flushing of pipes.
- The comments mention prior stdin behavior differences versus `archive_read_open_fd`, which is a direct hint that EOF/flush regressions matter here.
