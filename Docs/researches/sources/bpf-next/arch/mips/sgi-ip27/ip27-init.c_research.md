# Research: sources/bpf-next/arch/mips/sgi-ip27/ip27-init.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip27/ip27-init.c`
- Purpose: core IP27 initialization for per-hub/per-CPU setup, mode validation, SMP registration, and PROM entry.
- Key symbols: `master_nasid`, `sn_cpu_info[]`, `per_hub_init()`, `per_cpu_init()`, `plat_mem_setup()`, `get_system_type()`, `prom_init()`.
- Dependencies/integration: registers `ip27_smp_ops`, installs reboot hooks, initializes Hub timeout/RTC state, copies exception vectors to nonzero nodes, validates M-vs-N mode against Kconfig, and delegates memory setup to `prom_meminit()`.
- Risks/study notes: node-local exception-vector copying and CALIAS switching are central here. The mode check is fatal on mismatch, so configuration errors surface very early.
