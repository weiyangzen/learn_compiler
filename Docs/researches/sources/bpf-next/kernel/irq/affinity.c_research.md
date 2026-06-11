# Research: sources/bpf-next/kernel/irq/affinity.c

Source group: `group-003915-721e09cc581e`
Grouped report: `Docs/researches/groups/group-003915-721e09cc581e_research.md`

## `sources/bpf-next/kernel/irq/affinity.c`
Helper logic for distributing interrupt vectors across CPUs: `irq_create_affinity_masks()` computes `irq_affinity_desc` arrays, honoring `pre_vectors`/`post_vectors`, optional driver `calc_sets()`, and CPU grouping via `group_cpus_evenly()`. `irq_calc_affinity_vectors()` then estimates usable vector count based on reserved vectors and possible CPUs. Integration role is preallocation/setup support for multiqueue drivers; risk is mostly policy correctness, especially when callback-provided set sizes and available vectors diverge.
