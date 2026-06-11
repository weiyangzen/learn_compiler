# Research: sources/bpf-next/arch/x86/kernel/cpu/mce/Makefile

Source group: `group-000925-303a7acfca65`
Grouped report: `Docs/researches/groups/group-000925-303a7acfca65_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/mce/Makefile`
- Purpose: build wiring for x86 machine-check support objects.
- Important symbols/config: always builds `core.o severity.o genpool.o`; optional objects are controlled by `CONFIG_X86_ANCIENT_MCE`, `CONFIG_X86_MCE_INTEL`, `CONFIG_X86_MCE_AMD`, `CONFIG_X86_MCE_THRESHOLD`, `CONFIG_X86_MCE_INJECT`, `CONFIG_ACPI_APEI`, and `CONFIG_X86_MCELOG_LEGACY`.
- Integration role: expresses subsystem composition boundaries: core handling, vendor backends, thresholding, APEI bridge, legacy userspace log device, and injector.
- Risks/study notes: feature availability in `internal.h` tracks these Kconfig gates closely; reading implementation requires watching which stubs are active when corresponding objects are omitted.
