# Research: sources/bpf-next/arch/arc/kernel/head.S

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/kernel/head.S`
`head.S` is ARC’s earliest boot assembly: it performs cache setup, vector base installation, status/config tweaks, optional HSDK CCM remapping, DSP init, clears BSS, records U-Boot ABI arguments, initializes `current`, and sets up the first kernel stack before jumping to `start_kernel`. Under SMP it also diverts secondary CPUs into a wait path and later `first_lines_of_secondary`. Dependencies include many arch register and helper macros. Risk: this is pre-C-runtime code, so ordering is critical and any wrong early register state can prevent boot or corrupt subsequent MMU/cache behavior.
