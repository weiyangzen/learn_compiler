# Research: sources/binutils-gdb/bfd/netbsd-core.c

Source group: `group-000143-dabacf36dca3`
Grouped report: `Docs/researches/groups/group-000143-dabacf36dca3_research.md`

## `sources/binutils-gdb/bfd/netbsd-core.c`
Purpose: Read-only BFD backend for NetBSD/OpenBSD-style core dumps, exposing core segments as BFD sections and reporting failing command/signal.

Important symbols/configuration:
- Machine-ID quirk: `M_SPARC64_OPENBSD` aliases `M_MIPS1`.
- StackGhost cookie split points: `SPARC_WCOOKIE_OFFSET`, `SPARC64_WCOOKIE_OFFSET`.
- Backend-private state: `struct netbsd_core_struct { struct core core; }`.
- Entry point: `netbsd_core_file_p`.
- Target vector: `const bfd_target core_netbsd_vec`.

Dependencies:
- System core layout from `<sys/core.h>` and related platform headers.
- BFD core section creation APIs and generic core helpers.

Integration role:
- `netbsd_core_file_p` reads `struct core`, validates `COREMAGIC`, then iterates `c_nseg` segment headers.
- Each segment becomes a BFD section: `.reg`, `.data`, `.stack`, or `.unknown`.
- For CPU segments on OpenBSD/NetBSD sparc variants, it truncates `.reg` and emits a separate `.wcookie` section for StackGhost cookie data.
- It maps machine IDs to BFD architecture/machine selections for downstream consumers like GDB.
- Exposes `core.c_name` and `core.c_signo` through `netbsd_core_file_failing_command` and `netbsd_core_file_failing_signal`.

Risks:
- Assumes host-visible kernel structs match file layout; this backend is inherently platform-header-coupled.
- Any unrecognized `CORE_GETFLAG(coreseg)` becomes `.unknown`, which preserves bytes but loses semantic structure.
- Byte-swap operations are intentionally invalid; wrong-endian use aborts through `swap_abort`.

Study notes:
- This file is narrowly a decoder/sectionizer, not a generic core abstraction.
- The sparc/sparc64 `.wcookie` split is the main nontrivial policy embedded here.
