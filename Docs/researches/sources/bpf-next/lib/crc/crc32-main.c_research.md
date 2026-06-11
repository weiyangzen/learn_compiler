# Research: sources/bpf-next/lib/crc/crc32-main.c

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/crc32-main.c`
- Purpose: generic CRC32/CRC32C core, table-driven base routines, optional arch override include, exported public APIs, and arch init hook.
- Key symbols: `crc32_le_base()`, `crc32_be_base()`, `crc32c_base()`, `crc32_le()`, `crc32_be()`, `crc32c()`, `crc32_optimizations()`. It includes generated `crc32table.h` and optionally `$(SRCARCH)/crc32.h`.
- Risks/study notes: arch acceleration is wired entirely through macro substitution, so the base routines must remain available to arch wrappers. `crc32table.h` is generated at build time, making the build scripts part of functional correctness.
