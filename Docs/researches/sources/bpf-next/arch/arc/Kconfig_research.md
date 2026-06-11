# Research: sources/bpf-next/arch/arc/Kconfig

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/Kconfig`
Primary ARC architecture configuration matrix. It declares the `ARC` arch, selects broad generic kernel features, defines ISA/core choices, SMP, cache, MMU/page-size, DSP/FPU-adjacent options, memory layout knobs, debugging, and build-time DTB selection. Integration role is central feature gating for almost every ARC header/source in this subset; risk is option interdependence, especially ISA-vs-feature constraints and page-table/MMU combinations.
