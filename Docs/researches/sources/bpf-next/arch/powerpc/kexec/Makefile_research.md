# Research: sources/bpf-next/arch/powerpc/kexec/Makefile

Source group: `group-000826-3b58d526b068`
Grouped report: `Docs/researches/groups/group-000826-3b58d526b068_research.md`

## `sources/bpf-next/arch/powerpc/kexec/Makefile`
- Purpose: builds PowerPC kexec core, width-specific sources, crash dump, and kexec-file support while disabling some instrumentation.
- Important symbols/config: `obj-y += core.o core_$(BITS).o ranges.o`, optional `relocate_32.o`, `file_load*`, `vmcore_info.o`, and `crash.o`; disables GCOV/KCOV/UBSAN/KASAN for sensitive objects.
- Integration/risk/study notes: build selection shows split between generic machine_kexec logic and width-specific relocation code. Sanitizer suppression is important because this code runs in reboot/crash contexts.
