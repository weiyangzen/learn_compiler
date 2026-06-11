# Research: sources/bpf-next/arch/powerpc/platforms/powernv/powernv.h

Source group: `group-000847-40d65bb474c9`
Grouped report: `Docs/researches/groups/group-000847-40d65bb474c9_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/powernv.h`
- Purpose: small internal platform header collecting PowerNV-local init hooks and cross-file prototypes not housed in generic `asm/powernv.h`.
- Important symbols/config: prototypes for `pnv_pci_init()/shutdown()`, `pnv_lpc_init()`, OPAL event helpers, `pnv_platform_error_reboot()`, memcons helpers, optional SMP and PCI stubs under config guards.
- Dependencies: generic asm PowerNV header and build-time config options.
- Integration role: lightweight glue so platform source files can call each other without exposing these declarations more broadly.
- Risks: minimal; mostly interface definition.
- Study notes: memcons helper declarations tie this header to `opal-msglog.c`, and OPAL event prototypes tie it to `opal-irqchip.c`/`opal.c`.
