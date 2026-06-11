# Research: sources/bpf-next/arch/loongarch/kernel/efi.c

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/kernel/efi.c`
- Purpose/keys: EFI system-table parsing, config-table discovery (`boot_memmap`, FDT, primary display), runtime-services enablement, sysfb primary-display init, EFI memory-map early init/reservation, and poweroff/runtime policy.
- Deps/role: bridges firmware tables to memblock, runtime services, kdump preservation, sysfb, and optional DT handoff.
- Risks/notes: explicitly reserves EFI boot memmap for kdump correctness; runtime services are gated on both firmware presence and policy. Primary display table is zeroed after copying, suggesting one-shot ownership transfer.
