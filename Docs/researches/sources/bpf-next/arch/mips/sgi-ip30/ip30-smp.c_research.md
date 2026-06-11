# Research: sources/bpf-next/arch/mips/sgi-ip30/ip30-smp.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip30/ip30-smp.c`
- Purpose: SMP bring-up for IP30 using firmware-populated `MPCONF` records and HEART L2 IPIs.
- Key symbols: `struct mpconf`, `ip30_smp_send_ipi_single()`, `ip30_smp_setup()`, `ip30_smp_boot_secondary()`, `ip30_smp_init_cpu()`, `ip30_smp_finish()`, `ip30_smp_ops`.
- Dependencies/integration: discovers CPUs by scanning fixed memory at `MPCONF_ADDR`, boots secondaries by writing launch/stack fields into those records, and uses HEART interrupt bits for reschedule and call-function IPIs.
- Risks/study notes: CPU numbering is nontrivial: `__cpu_number_map` / `__cpu_logical_map` are updated with a separate `ncpu` counter, so it is worth verifying how that interacts with generic SMP expectations. The code also hard-switches coherency mode for SMP.
