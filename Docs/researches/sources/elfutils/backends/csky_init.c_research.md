# Research: sources/elfutils/backends/csky_init.c

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/elfutils/backends/csky_init.c`
Purpose: registers C-SKY hooks for relocations, ABI CFI, core notes, object attributes, machine flags, simple reloc typing, register info, section names, and live-register fetching. It sets `frame_nregs = 38`.

Dependencies: `common-reloc.c` and C-SKY hook implementations. Integration role: main backend bootstrap for C-SKY ELF support.

Risks/study notes: no perf-sample or unwind hooks are visible here, so live unwinding support is limited. `RELOC_PREFIX` uses `R_CKCORE_`, which is easy to miss if searching for `R_CSKY_*`.
