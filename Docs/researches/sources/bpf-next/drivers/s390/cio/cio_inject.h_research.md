# Research: sources/bpf-next/drivers/s390/cio/cio_inject.h

Source group: `group-003156-875e7690b54f`
Grouped report: `Docs/researches/groups/group-003156-875e7690b54f_research.md`

## `sources/bpf-next/drivers/s390/cio/cio_inject.h`
Purpose: optional declarations for CRW injection support.

- Important symbols: guarded by `CONFIG_CIO_INJECT`; exports `cio_inject_enabled` static key declaration and `stcrw_get_injected()`.
- Dependencies: `asm/crw.h` only when config is enabled.
- Integration role: lets lower-level CRW retrieval code consult injected data when the feature is built.
- Risks: no fallback declarations outside `CONFIG_CIO_INJECT`, so callers must also be config-guarded.
- Study notes: header is intentionally narrow; policy and debugfs interface live in `cio_inject.c`.
