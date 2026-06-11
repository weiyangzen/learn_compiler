# Research: sources/bpf-next/tools/lib/bpf/zip.c

Source group: `group-004428-638999740912`
Grouped report: `Docs/researches/groups/group-004428-638999740912_research.md`

## `sources/bpf-next/tools/lib/bpf/zip.c`
- Purpose: minimal ZIP archive reader for locating raw entry data inside simple ZIP files.
- Important symbols: packed on-disk structs `end_of_cd_record`, `cd_file_header`, `local_file_header`; runtime APIs `zip_archive_open()`, `zip_archive_close()`, `zip_archive_find_entry()`.
- Dependencies: `mmap`/`open`/`lseek`, internal bounds helper `check_access()`, and exact PKZIP layout assumptions.
- Integration role: read-only utility for libbpf code that needs random access to named files inside archives without full ZIP extraction logic.
- Risks/study notes: explicitly rejects ZIP64, multipart archives, encrypted entries, and data-descriptor/streaming mode; all offsets are 32-bit; correctness depends on careful bounds checks over packed, potentially misaligned structures.
