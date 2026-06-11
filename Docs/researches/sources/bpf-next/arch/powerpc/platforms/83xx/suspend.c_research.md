# Research: sources/bpf-next/arch/powerpc/platforms/83xx/suspend.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/83xx/suspend.c`
- Purpose/role: Linux-side suspend glue for MPC83xx PMC hardware; exposes standby vs deep-sleep, handles PCI agent wake semantics, saves a few SOC registers, and calls the assembly deep-sleep routine when needed.
- Key symbols/deps: `struct mpc83xx_pmc`, `mpc83xx_suspend_ops`, `pmc_probe`, `agent_thread_fn`, `fsl_deep_sleep()`, device-tree match table `pmc_match`, MMIO helpers `in_be32/out_be32`, `mpc6xx_enter_standby()`, `pm_suspend()`.
- Risks/study notes: shared global state (`deep_sleeping`, `wake_from_pci`, `pci_pm_state`) makes suspend sequencing race-prone; comments explicitly note userspace suspend vs PCI-agent suspend races on preempt/SMP kernels.
