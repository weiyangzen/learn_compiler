# Research: sources/bpf-next/arch/m68k/include/asm/oplib.h

Source group: `group-000761-0c17bbb7cc01`
Grouped report: `Docs/researches/groups/group-000761-0c17bbb7cc01_research.md`

## `sources/bpf-next/arch/m68k/include/asm/oplib.h`
Purpose: C API for PROM library operations. Key symbols: global firmware state (`romvec`, `prom_vers`, `prom_root_node`) and dozens of `prom_*` helpers for I/O, device tree, memory, SMP, console. Integration/risk/study: higher-level firmware-facing code should use this rather than raw `linux_romvec` callbacks.
