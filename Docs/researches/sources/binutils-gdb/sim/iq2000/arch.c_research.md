# Research: sources/binutils-gdb/sim/iq2000/arch.c

Source group: `group-000618-c66c546423f2`
Grouped report: `Docs/researches/groups/group-000618-c66c546423f2_research.md`

## `sources/binutils-gdb/sim/iq2000/arch.c`
- Purpose: exposes the machine list for the IQ2000 simulator family.
- Key symbols: `iq2000_sim_machs[]` contains `&iq2000_mach` only when `HAVE_CPU_IQ2000BF` is defined, terminated by `0`.
- Dependencies/integration: depends on `sim-main.h`, `bfd.h`, and the generated `iq2000_mach` object from `model.c`; likely consumed by simulator registration code.
- Risks/study notes: tiny generated glue file; architecture availability is compile-time gated by `HAVE_CPU_IQ2000BF`.
