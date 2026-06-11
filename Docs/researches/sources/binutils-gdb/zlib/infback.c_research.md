# Research: sources/binutils-gdb/zlib/infback.c

Source group: `group-000672-af164769aa4d`
Grouped report: `Docs/researches/groups/group-000672-af164769aa4d_research.md`

## `sources/binutils-gdb/zlib/infback.c`
- Purpose: alternate inflate engine using callback-based input/output instead of caller-owned `next_in/next_out` buffers. Key API is `inflateBackInit_`, `inflateBack`, `inflateBackEnd`; important support pieces are `fixedtables()` and the bit/input/output macros (`PULL`, `NEEDBITS`, `ROOM`, etc.).
- Dependencies/integration: shares core data structures and table builders with normal inflate via `zutil.h`, `inftrees.h`, `inflate.h`, and `inffast.h`; intended to link instead of, not alongside conceptually, normal streaming inflate code. Risks/study notes: callback failure is surfaced as `Z_BUF_ERROR`, `BUILDFIXED` mode is explicitly not thread-safe on first table construction, and correctness depends on caller-provided window lifetime and callback discipline.
