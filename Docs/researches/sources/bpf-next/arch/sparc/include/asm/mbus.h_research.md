# Research: sources/bpf-next/arch/sparc/include/asm/mbus.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/mbus.h`
- Purpose: MBUS CPU-module taxonomy, errata flags, and helpers to read CPU/module IDs.
- Key symbols/config: `enum mbus_module`, global module/revision externs, `HWBUG_*` flags, vendor/revision constants for Ross/Viking/LSI/Fujitsu, and inline `get_cpuid()` / `get_modid()`.
- Dependencies/integration: low-level cache/MMU/platform code uses this to tailor behavior to module errata.
- Risks/study notes: this is legacy-silicon support; error-handling paths likely branch on the `HWBUG_*` bitmap elsewhere.
