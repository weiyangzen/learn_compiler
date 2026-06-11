# Research: sources/bpf-next/arch/arm/common/Makefile

Source group: `group-000691-17593253fe06`
Grouped report: `Docs/researches/groups/group-000691-17593253fe06_research.md`

## `sources/bpf-next/arch/arm/common/Makefile`
Purpose: Build manifest for shared ARM common code.

Important symbols/configuration: Always builds `firmware.o`; conditionally builds `sa1111.o`, `krait-l2-accessors.o`, `locomo.o`, `sharpsl_param.o`, `scoop.o`, `secure_cntvoff.o`, and MCPM/bL switcher pieces. `CFLAGS_REMOVE_mcpm_entry.o = -pg` disables profiling instrumentation for fragile low-level power code.

Dependencies/integration: Ties Kconfig symbols to compilation units.

Risks/study notes: `mcpm_entry.o` being exempted from `-pg` is important; tracing/profiling low-level suspend/resume code would likely break it.
