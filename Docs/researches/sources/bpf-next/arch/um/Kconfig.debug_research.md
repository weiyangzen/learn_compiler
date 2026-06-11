# Research: sources/bpf-next/arch/um/Kconfig.debug

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/Kconfig.debug`
Purpose: UML-specific debug/profiling toggles.

Important symbols/configuration: `GPROF` requires `DEBUG_INFO` and `FRAME_POINTER`; `GCOV` requires `DEBUG_INFO` and forbids `KCOV`/`MODULES`; `EARLY_PRINTK` defaults on and writes logs directly to stdout.

Dependencies/integration: these symbols affect instrumentation in the UML kernel build and interact with the main Kconfig selects in `arch/um/Kconfig`.

Risks/study notes: `GCOV` and `KCOV` are mutually exclusive here, and `GCOV` is disabled for modular builds. `EARLY_PRINTK` being default-on changes very early boot visibility and can affect debugging expectations.
