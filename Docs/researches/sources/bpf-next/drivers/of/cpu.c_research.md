# Research: sources/bpf-next/drivers/of/cpu.c

Source group: `group-002939-02b4062927b4`
Grouped report: `Docs/researches/groups/group-002939-02b4062927b4_research.md`

## `sources/bpf-next/drivers/of/cpu.c`
CPU-focused OF helpers that map logical CPUs to DT nodes and hardware IDs. Key routines are `of_get_cpu_hwid()`, weak arch hooks `arch_match_cpu_phys_id()` / `arch_find_n_match_cpu_physical_id()`, `of_get_cpu_node()`, `of_cpu_node_to_id()`, and `of_get_cpu_state_node()` for idle-state discovery via either `power-domains` or `cpu-idle-states`. Study notes: PowerPC gets a special `ibm,ppc-interrupt-server#s` lookup path, and correctness of CPU-node matching depends on architecture overrides for physical-ID semantics.
