# Research: sources/elfutils/debuginfod/libdebuginfod.map

Source group: `group-004707-20718ec96a3a`
Grouped report: `Docs/researches/groups/group-004707-20718ec96a3a_research.md`

## `sources/elfutils/debuginfod/libdebuginfod.map`
- **Purpose:** ELF version script controlling exported `libdebuginfod` symbols and symbol-version evolution.
- **Important symbols/configuration:** Symbols are introduced incrementally from `ELFUTILS_0.178` through `ELFUTILS_0.195`. Newer APIs are added without removing earlier versions: section lookup, metadata lookup, header access, verbose FD control, and default progress callback all appear as later ABI extensions.
- **Integration role:** This is the shared-library ABI contract corresponding to declarations in `debuginfod.h.in`.
- **Risks/study notes:** Any change to public API must be reflected here to preserve versioned ABI. It is also the quickest source for determining when a client-facing symbol became available.
