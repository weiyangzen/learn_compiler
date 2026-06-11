# Research: sources/bpf-next/arch/arm/mach-shmobile/setup-rcar-gen2.c

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-shmobile/setup-rcar-gen2.c`
Common DT machine support for R-Car Gen2 and RZ/G1, chiefly timer initialization: reset `CNTVOFF` if needed, derive counter frequency from DT/SoC rules, program the ARM global timer block, then call `of_clk_init()` and `timer_probe()`. Major dependencies are PSCI detection, `secure_cntvoff_init()`, CPG clock DT parsing, and the arch timer MMIO block; risk centers on secure-vs-nonsecure assumptions and fallback frequency heuristics.
