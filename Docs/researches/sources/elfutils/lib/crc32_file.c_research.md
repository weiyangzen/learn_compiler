# Research: sources/elfutils/lib/crc32_file.c

Source group: `group-004707-20718ec96a3a`
Grouped report: `Docs/researches/groups/group-004707-20718ec96a3a_research.md`

## `sources/elfutils/lib/crc32_file.c`
- **Purpose:** Computes a file descriptor’s CRC-32, preferring `mmap` and falling back to `pread`.
- **Important symbols/configuration:** `crc32_file(int fd, uint32_t *resp)` first `fstat`s, then tries full-file mapping; on `ENOMEM` it halves the mapping size down to page multiples; otherwise it iterates with `pread` into an 8 KiB stack buffer.
- **Dependencies/integration:** Uses `crc32()` from `crc32.c`, plus `libeu.h`, `system.h`, `mmap`, `pread`, and `TEMP_FAILURE_RETRY`.
- **Risks/study notes:** `size_t mapsize = st.st_size` narrows `off_t` to `size_t`; the remap loop uses `MAP_FIXED` to slide the mapping window; callers must inspect the `-1` return path for I/O failure.
