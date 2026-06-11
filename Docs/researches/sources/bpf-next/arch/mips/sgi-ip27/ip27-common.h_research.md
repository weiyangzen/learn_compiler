# Research: sources/bpf-next/arch/mips/sgi-ip27/ip27-common.h

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip27/ip27-common.h`
- Purpose: shared declarations for IP27 platform code.
- Key symbols: `master_nasid`, init helpers (`cpu_node_probe`, `hub_rtc_init`, `install_ipi`, `per_cpu_init`, `replicate_kernel_text`, etc.), `ip27_smp_ops`.
- Dependencies/integration: ties together init, timer, NUMA, NMI, reboot, and SMP files.
- Risks/study notes: header only; useful as a map of cross-file responsibilities.
