# Research: sources/bpf-next/tools/testing/selftests/bpf/sdt.h

Source group: `group-004603-0a7561217914`
Grouped report: `Docs/researches/groups/group-004603-0a7561217914_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/sdt.h`
- **Purpose:** Large public-domain macro framework for SystemTap/DTrace-style static user probes in C, C++, and assembly.
- **Key symbols/config:** `STAP_PROBE{,1..12}`, `STAP_PROBEV`, `STAP_PROBE_ASM`, operand encoding macros, note emission body `_SDT_ASM_BODY`, architecture-specific operand templates, optional semaphore support.
- **Dependencies/integration/risk notes:** Integrates via inline asm and ELF note sections (`.note.stapsdt`, `.stapsdt.base`); strongly ABI/tooling-relevant because debuggers/tracers decode emitted operand strings. Main study risk is macro complexity and architecture/compiler corner cases: operand constraints, signedness encoding, COMDAT handling, and C vs C++ type treatment.
