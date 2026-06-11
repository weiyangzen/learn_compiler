# Research: sources/bpf-next/arch/powerpc/sysdev/mpic.h

Source group: `group-000853-d2817b39254f`
Grouped report: `Docs/researches/groups/group-000853-d2817b39254f_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/mpic.h`
- Purpose: private MPIC support header declaring optional MSI and Freescale error-interrupt helpers plus common control APIs.
- Key symbols/config: conditional stubs for `mpic_msi_*`, `mpic_pasemi_msi_init()`, `mpic_map_error_int()/mpic_err_int_init()/mpic_setup_error_int()`, and exported core helpers like `mpic_set_irq_type()` and `mpic_reset_core()`.
- Dependencies/integration/risks: this header isolates optional subsystems behind config guards; callers must handle stub return values like `-1` or no-op semantics.
