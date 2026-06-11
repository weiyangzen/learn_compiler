# Research: sources/bpf-next/arch/um/include/shared/smp.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/shared/smp.h`
- Purpose: shared SMP helpers visible to both kernel and host-side code.
- Important symbols: `uml_ncpus`, `uml_curr_cpu()`, `uml_start_secondary()`, `uml_ipi_handler()`.
- Dependencies/integration: scheduler/current-task lookup and SMP startup/IPI code.
- Risks/study notes: non-SMP builds collapse to `uml_ncpus=1` and `uml_curr_cpu()=0`.
