# Research: sources/elfutils/src/strings.c

Source group: `group-004720-4dd92a059c80`
Grouped report: `Docs/researches/groups/group-004720-4dd92a059c80_research.md`

## `sources/elfutils/src/strings.c`
- Purpose: implements a `strings`-like scanner that can inspect whole files or only loaded ELF sections, with support for 7-bit/8-bit/16-bit/32-bit character encodings and optional address/file-name prefixes.
- Important symbols/configuration: global flags include `entire_file`, `min_len`, `bytes_per_char`, `big_endian`, `char_7bit`, `print_file_name`, and `radix`; `process_chunk()` handles 1-byte encodings, `process_chunk_mb()` handles multi-byte encodings; `read_block()` chooses between mmap-backed scanning and fallback reads.
- Dependencies: `argp`; `libelf`/`gelf` when section-limited scanning is possible; `libeu` helpers like `xmalloc`/`xstrndup`; `mmap`, `mprotect`, `posix_madvise`, and `posix_fadvise` for I/O strategy.
- Integration role: `main()` parses options, decides stdin vs file input, then either scans raw bytes with `read_fd()` or iterates ELF sections with `read_elf()` and calls `read_block()` on each interesting region.
- Risks: `process_chunk_mb()` advances `buf` and `len` one byte at a time even when `bytes_per_char` is 2 or 4, so multibyte decoding is sliding/overlapping rather than character-aligned; section-limited mode trusts `SHF_ALLOC`/`SHT_NOBITS` only and does not inspect segment layout; mmap remapping logic is complex and heavily offset/alignment-sensitive.
- Study notes: a string is only emitted when terminated by a non-printable/NUL boundary; trailing collected bytes are intentionally dropped at EOF if no terminator was seen; `read_elf()` validates section extents against file size and reports out-of-file sections before skipping them.
