# Research: sources/bpf-next/arch/loongarch/kernel/image-vars.h

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/image-vars.h`
Purpose: EFI stub symbol alias table for the kernel image. Important entries map `__efistub_*` names to `strcmp`, `kernel_entry`, size symbols, and optionally `sysfb_primary_display`. Dependencies are `CONFIG_EFI_STUB` and EFI stub build/link expectations. Integration role: exposes selected kernel symbols to the stub without hard-coding raw names. Risk: this is linker-script-facing glue, so renaming underlying symbols without updating aliases breaks EFI stub integration.
