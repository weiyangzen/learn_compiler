# Research: sources/bpf-next/arch/arm/mach-mstar/mstarv7.c

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-mstar/mstarv7.c`
- DT machine support plus custom memory barrier and SMP boot. It maps an “L3 bridge” block and installs `soc_mb = mstarv7_mb` to flush pending writes for DMA correctness; with SMP it can boot only CPU1 by programming a boot address and unlock register in `mstar,smpctrl`.
- Dependencies: DT MMIO lookup, `soc_mb`, and `secondary_startup_arm`. Risks/study notes: DMA correctness depends on successfully installing `soc_mb`; the SMP path explicitly rejects CPUs other than 1.
