# Research: sources/elfutils/backends/aarch64_regs.c

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/elfutils/backends/aarch64_regs.c`
Purpose: maps AArch64 DWARF register numbers to names, sets, bit widths, and DWARF types. It covers `x0..x30`, `sp`, `elr`, `ra_sign_state`, and `v0..v31`, returning zero for gaps/reserved ranges.

Dependencies: `vsnprintf`, DWARF attribute encodings, and `libebl_CPU.h`. Integration role: user-visible register naming for diagnostics/readelf plus backend metadata for unwind logic.

Risks/study notes: returning `128` when `name == NULL` exposes the backend’s max register count, which must stay aligned with `frame_nregs` expectations. `regno 32` deliberately returns unnamed/zero, so callers must tolerate holes.
