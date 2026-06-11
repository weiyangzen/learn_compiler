# Research: sources/bpf-next/arch/x86/kernel/pmem.c

Source group: `group-000931-b7b7fbdb50d4`
Grouped report: `Docs/researches/groups/group-000931-b7b7fbdb50d4_research.md`

## `sources/bpf-next/arch/x86/kernel/pmem.c`
- Purpose: triggers autoload/registration of the legacy E820 persistent-memory platform device when persistent-memory IO resources exist.
- Important symbols/config: `register_e820_pmem()`, helper `found()`, and `device_initcall`.
- Dependencies/integration: scans iomem resources via `walk_iomem_res_desc(IORES_DESC_PERSISTENT_MEMORY_LEGACY, ...)`, then creates platform device `"e820_pmem"` expected by `drivers/nvdimm/e820.c`.
- Risks: intentionally shallow detection; this file does not validate regions beyond existence.
- Study notes: it is a probe trigger, not the pmem implementation.
