# Research: sources/bpf-next/arch/arm/mach-davinci/pm_domain.c

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-davinci/pm_domain.c`
- Purpose and role: runtime PM domain fallback for non-DT/platform-bus devices.
- Key symbols/config: `davinci_pm_domain`, `platform_bus_notifier`, `davinci_pm_runtime_init()` with `core_initcall`.
- Dependencies, risks, study notes: if DT is populated it does nothing, expecting genpd/DT to handle PM; otherwise it installs `pm_clk` integration on `platform_bus_type`.
