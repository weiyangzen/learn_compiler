# Research: sources/bpf-next/include/asm-generic/mshyperv.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/mshyperv.h`
- Purpose: large arch-generic interface for Hyper-V guest/root partition interaction.
- Key symbols/config: `struct ms_hyperv_info`, hypercall APIs (`hv_do_hypercall`, fast/rep variants), result helpers, CPU-to-VP mapping, partition-type helpers, extensive `CONFIG_HYPERV`, `CONFIG_MSHV_ROOT`, `CONFIG_HYPERV_VTL_MODE` gating.
- Dependencies/integration: depends on Hyper-V TLFS headers, cpumasks, NUMA, NMI watchdog, per-CPU buffers, device DMA setup, and many runtime globals.
- Risks/study notes: this is a major integration header with ABI-like bitfield/layout contracts; the rep-hypercall loop, VPset construction, and partition-mode conditionals are key study areas.
