# Research: sources/bpf-next/arch/sparc/include/asm/io.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/io.h`
- Purpose: common SPARC I/O shim selecting `io_32.h` vs `io_64.h` and defining big-endian convenience accessors.
- Key symbols/config: `readb_be/readw_be/readl_be` and matching writes are mapped to `__raw_*`, then `asm-generic/io.h` is included.
- Dependencies/integration: central include for driver MMIO/PIO access; arch width is selected by `__sparc__` and `__arch64__`.
- Risks/study notes: on SPARC, “raw” and regular accessors differ in endian/ASI behavior, so the `_be` aliases are meaningful rather than cosmetic.
