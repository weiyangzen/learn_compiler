# Research: sources/bpf-next/include/linux/pm_domain.h

Source group: `group-003802-8d7deb1463f2`
Grouped report: `Docs/researches/groups/group-003802-8d7deb1463f2_research.md`

## `sources/bpf-next/include/linux/pm_domain.h`
Defines the generic power-domain (genpd) kernel interface: attachment flags (`PD_FLAG_*`), provider flags (`GENPD_FLAG_*`), core objects (`generic_pm_domain`, `generic_pm_domain_data`, `gpd_link`), and attach/detach/performance-state APIs. It depends on the device model, runtime PM, DT/OF, OPP, notifier, locking, and CPU mask types; the `CONFIG_PM_GENERIC_DOMAINS*`, `CONFIG_PM`, and `CONFIG_PM_GENERIC_DOMAINS_OF` guards provide either real APIs or ENOSYS/EOPNOTSUPP stubs. Integration-wise this is the contract between PM-domain providers, consumers, OF plumbing, and runtime PM/OPP performance-state handling; study `generic_pm_domain` field semantics carefully because backend callbacks, state accounting, notifier ordering, and lock flavor (`mutex`/`spinlock`/`raw_spinlock`) are central correctness risks.
