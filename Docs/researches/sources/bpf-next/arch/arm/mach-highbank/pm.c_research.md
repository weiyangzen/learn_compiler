# Research: sources/bpf-next/arch/arm/mach-highbank/pm.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-highbank/pm.c`
- Purpose: Highbank suspend-to-RAM integration via PSCI CPU suspend.
- Important symbols: `HIGHBANK_SUSPEND_PARAM`, `highbank_suspend_finish()`, `highbank_pm_enter()`, `highbank_pm_ops`, `highbank_pm_init()`.
- Dependencies/integration/risk: relies entirely on `psci_ops.cpu_suspend`; cluster and CPU PM enter/exit pairing is important for correctness.
