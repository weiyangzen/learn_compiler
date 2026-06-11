# Research: sources/bpf-next/arch/sparc/include/asm/oplib_32.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/oplib_32.h`
- Purpose: 32-bit SPARC OpenPROM library API.
- Key symbols/config: `romvec`, PROM version globals, `prom_init()`, reboot/halt/printf/console helpers, CPU start, device-tree traversal/property APIs, range-application helpers, and CPU lookup helpers; also exports `prom_lock`.
- Dependencies/integration: wraps the low-level `linux_romvec` firmware interface from `openprom.h`.
- Risks/study notes: this API still exposes PROM-version branching (`V0/V2/V3/P1275`) as real runtime state, so consumers must tolerate old firmware behaviors.
