# Research: sources/bpf-next/lib/earlycpio.c

Source group: `group-003969-4b80db46995d`
Grouped report: `Docs/researches/groups/group-003969-4b80db46995d_research.md`

## `sources/bpf-next/lib/earlycpio.c`
- Purpose: early-boot scanner for uncompressed `cpio` headers, returning a `struct cpio_data` for the first matching regular file path/prefix before compressed initramfs content.
- Important symbols/config: `enum cpio_fields` describes fixed-width header fields; `find_cpio_data()` parses hex fields, validates magic, aligns name/data to 4-byte boundaries, and optionally reports `nextoff` for iteration.
- Dependencies/integration: depends on `PTR_ALIGN`, kernel string helpers, `MAX_CPIO_FILE_NAME`, and the caller providing a valid in-memory cpio blob.
- Risks/study notes: malformed headers stop scanning early (`goto quit`), only regular files are returned, and long names are truncated with `pr_warn`; for full-file lookup, callers must check that the returned `cd.name` is empty.
