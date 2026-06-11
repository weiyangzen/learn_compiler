# Research: sources/bpf-next/fs/ntfs/logfile.h

Source group: `group-003632-9ddb37e9932d`
Grouped report: `Docs/researches/groups/group-003632-9ddb37e9932d_research.md`

## `sources/bpf-next/fs/ntfs/logfile.h`
- Purpose: defines the on-disk restart-page/restart-area/log-client structures and constants for NTFS `$LogFile`.
- Important symbols: `MaxLogFileSize`, `DefaultLogPageSize`, `MinLogRecordPages`; `struct restart_page_header`, `struct restart_area`, `struct log_client_record`; flags like `RESTART_VOLUME_IS_CLEAN`; sentinel `LOGFILE_NO_CLIENT`.
- Dependencies: includes `layout.h` for base NTFS types and endianness.
- Integration role: schema/API header consumed by `logfile.c` to validate and interpret journal metadata.
- Risks: offsets and lengths are mixed absolute/relative values with 8-byte alignment requirements; callers must validate before dereferencing variable substructures.
- Study notes: comments here are unusually informative and effectively describe the journal state model used by `logfile.c`.
