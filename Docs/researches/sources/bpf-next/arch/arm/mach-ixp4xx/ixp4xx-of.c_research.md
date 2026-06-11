# Research: sources/bpf-next/arch/arm/mach-ixp4xx/ixp4xx-of.c

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-ixp4xx/ixp4xx-of.c`
- Minimal DT machine descriptor for four IXP4xx SoC families via compatible strings `intel,ixp42x`..`intel,ixp46x`.
- Study note: there is no extra init hook here; board differentiation is expected to happen in DT and shared subsystems.
