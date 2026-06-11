# Research: sources/binutils-gdb/bfd/hosts/dpx2.h

Source group: `group-000139-4e0d5ded2a42`
Grouped report: `Docs/researches/groups/group-000139-4e0d5ded2a42_research.md`

## `sources/binutils-gdb/bfd/hosts/dpx2.h`
- Purpose: minimal DPX/2 host definitions for traditional core support.
- Important symbols/configuration: forces `NBPG` to `1`, defines `UPAGES` from `USIZE * NBPP`, and maps runtime addresses via `u.u_exdata.ux_datorg` and `USERSTACK`.
- Dependencies: `<sys/param.h>` plus a `u` structure with `u_exdata.ux_datorg`.
- Integration role: overrides page/core sizing semantics for a host where core section sizes are explicitly stated to be bytes, not pages.
- Risks: redefining `NBPG` to `1` is unusual and easy to misuse if shared with code expecting real page size; correctness depends on host headers supplying `USIZE`, `NBPP`, `USERSTACK`.
- Study notes: the interesting detail is the byte-oriented reinterpretation of page macros, which likely exists only to keep generic core code working.
