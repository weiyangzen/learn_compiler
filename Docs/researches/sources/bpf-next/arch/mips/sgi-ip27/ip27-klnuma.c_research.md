# Research: sources/bpf-next/arch/mips/sgi-ip27/ip27-klnuma.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip27/ip27-klnuma.c`
- Purpose: kernel-text replication policy and per-node kernel-address metadata for NUMA IP27 systems.
- Key symbols: `ktext_repmask`, `setup_replication_mask()`, `set_ktext_source()`, `copy_kernel()`, `replicate_kernel_text()`, `node_getfirstfree()`.
- Dependencies/integration: depends on mapped-kernel address helpers, `hub_data(nasid)->kern_vars`, and the global data area `GDA`.
- Risks/study notes: the replication policy is intentionally simplistic: node 0 always, optionally every online node. Comments explicitly note topology/headless-node limitations.
