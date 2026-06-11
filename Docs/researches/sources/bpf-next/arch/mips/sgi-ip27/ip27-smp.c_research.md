# Research: sources/bpf-next/arch/mips/sgi-ip27/ip27-smp.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip27/ip27-smp.c`
- Purpose: CPU discovery, IPI transport, secondary boot, and SMP ops definition for IP27.
- Key symbols: `node_scan_cpus()`, `cpu_node_probe()`, `intr_clear_all()`, `ip27_send_ipi_single()`, `ip27_boot_secondary()`, `ip27_smp_setup()`, `ip27_smp_ops`.
- Dependencies/integration: enumerates CPUs from KL config, sets `cputonasid`/`cputoslice`, boots secondaries with `LAUNCH_SLAVE`, and relies on earlier kernel-text replication.
- Risks/study notes: discovery uses KL `virtid` for `cpu_possible` but fills `cputonasid/cputoslice/sn_cpu_info` indexed by discovery order (`cpus_found`), so CPU-ID mapping is subtle and worth tracing through the generic MIPS SMP layer.
