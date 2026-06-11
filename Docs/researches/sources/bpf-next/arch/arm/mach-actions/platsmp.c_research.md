# Research: sources/bpf-next/arch/arm/mach-actions/platsmp.c

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/mach-actions/platsmp.c`
Implements Actions S500 SMP secondary-CPU bring-up. Key symbols are `s500_wakeup_secondary()`, `s500_smp_boot_secondary()`, `s500_smp_prepare_cpus()`, and `s500_smp_ops`; the code maps timer/SPS/optional SCU DT nodes, powers CPUs 2/3 via `owl_sps_set_pg()`, writes `secondary_startup` to per-CPU timer scratch registers, raises `sev`, and sends a reschedule IPI. Integration role is DT-declared `CPU_METHOD_OF_DECLARE`; risks include early-boot DT/MMIO mapping failures, fixed register offsets (`OWL_CPU1_*`), and only partial core-count validation (`ncores` is read and logged but not enforced in the visible code).
