# Research: sources/binutils-gdb/sim/cris/crisv10f.c

Source group: `group-000604-2726ca384387`
Grouped report: `Docs/researches/groups/group-000604-2726ca384387_research.md`

## `sources/binutils-gdb/sim/cris/crisv10f.c`
CRIS v10-specific instantiation of the shared template plus a minimal interrupt implementation and a simple multiply timing model.

Important symbols and configuration:
- Defines `WANT_CPU_CRISV10F`, `BASENUM 10`, `CRIS_TLS_REGISTER 14`, then includes `cris-tmpl.c`.
- Under profiling, `..._u_multiply` always returns `1`, implying a fixed one-cycle multiply model.
- `MY(deliver_interrupt)` implements only `CRIS_INT_INT`:
  - rejects other interrupt types with `abort()`
  - aborts if called during prefixed instructions or from user mode
  - returns `0` if interrupts are disabled (`!GET_H_IBIT()`)
  - sets `PBIT`, reads vector entry from `IBR + vec*4`, stores current PC into `IRP`, and jumps to handler entrypoint.

Dependencies:
- Uses generated accessors/macros from the v10 CPU header via the template-generated names (`GET_H_IBIT`, `GET_H_UBIT`, `GET_H_SR`, `SET_H_SR`, `SET_H_PC`).
- Depends on simulator memory APIs `sim_core_read_buffer`, `sim_core_signal`, and endian helper `bfd_getl32`.

Integration role:
- This is the architecture-specific glue for CRIS v10: it specializes the template and supplies the missing interrupt semantics required by hardware/event delivery.

Risks:
- The file explicitly documents incomplete interrupt/user-mode handling. Special-register lockout, full privilege transitions, and some architectural corner cases are not modeled.
- Any interrupt type other than ordinary `CRIS_INT_INT` aborts.
- The code assumes no prefix/delay-slot interrupt entry and aborts if that assumption is violated.

Study notes:
- Compared with v32, v10 support is intentionally much thinner; most complexity lives in the shared template.
- The interrupt path is the main hand-written behavior unique to this file.
