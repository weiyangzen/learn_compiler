# Research: sources/binutils-gdb/gdb/features/rs6000/power-oea.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/power-oea.xml`
Large feature for Operating Environment Architecture registers: segment registers, BATs, SDR1, ASR, DAR/DSISR, SPRGs, SRRs, timebase, DEC, DABR, EAR. It is the major privileged-state extension reused by many embedded/classic PowerPC descriptions. Study note: this feature mixes 32-bit and 64-bit registers and uses historical feature name `OEA` rather than the newer `org.gnu.gdb.*` namespace.
