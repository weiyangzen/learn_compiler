# Research: sources/bpf-next/scripts/dtc/fdtoverlay.c

Source group: `group-004184-1744bc0b8453`
Grouped report: `Docs/researches/groups/group-004184-1744bc0b8453_research.md`

## `sources/bpf-next/scripts/dtc/fdtoverlay.c`
- Purpose: CLI wrapper that applies one or more overlay blobs (`.dtbo`) to a base DTB and writes the merged result.
- Important symbols/config: `apply_one()` copies both base and overlay before calling `fdt_overlay_apply()`, growing the temp buffer in `BUF_INCREMENT` chunks on `-FDT_ERR_NOSPACE`; `-i`, `-o`, `-v` control I/O and verbosity.
- Dependencies/integration: uses libfdt overlay APIs and `utilfdt_read/write`; links directly with libfdt objects per makefile.
- Risks: overlay application can intentionally invalidate both blobs on error, so the pre-copy strategy is essential; verbose mode is only informational and does not change error handling.
- Study notes: if application fails and the base lacks `/__symbols__`, it prints a targeted hint to compile the base with `-@`.
