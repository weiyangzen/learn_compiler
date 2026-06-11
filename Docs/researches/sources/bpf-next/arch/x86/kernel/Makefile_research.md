# Research: sources/bpf-next/arch/x86/kernel/Makefile

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/kernel/Makefile`
Purpose: build manifest for `arch/x86/kernel`, selecting objects, per-file instrumentation exclusions, and conditional subdirectories. Important symbols/config: `obj-y/obj-$(CONFIG_...)` lists, `KASAN_SANITIZE_*`, `KCOV_INSTRUMENT_*`, `CFLAGS_REMOVE_*`, `CFLAGS_head32.o/head64.o`. Dependencies/integration: encodes x86 kernel composition and special handling for fragile early-boot, unwind, kexec, tracing, and sanitizer interactions. Risks/study notes: comments document why instrumentation is disabled for specific files; these are valuable when analyzing missing coverage or sanitizer blind spots.
