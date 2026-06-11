# Research: sources/bpf-next/drivers/staging/vme_user/Kconfig

Source group: `group-003351-88a151c3b4ec`
Grouped report: `Docs/researches/groups/group-003351-88a151c3b4ec_research.md`

## `sources/bpf-next/drivers/staging/vme_user/Kconfig`
- Purpose: Kconfig menu for the staging VME bridge framework and related drivers.
- Important symbols/configuration: root `VME_BUS` gated on `PCI`; bridge drivers `VME_TSI148` and `VME_FAKE`; user-space access driver `VME_USER`.
- Dependencies: generic Kconfig symbols like `PCI`, `HAS_DMA`.
- Integration role: exposes the framework, a real bridge implementation, a fake bridge for development, and a userspace-facing VME access module.
- Risks: none in code; the staging status means broader maturity concerns exist, but not visible here.
- Study notes: `VME_BUS` only enables the framework; `VME_USER` is a separate consumer driver, not implied by enabling the bus.
