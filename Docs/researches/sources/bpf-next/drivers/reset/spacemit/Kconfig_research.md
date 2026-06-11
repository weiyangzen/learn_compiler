# Research: sources/bpf-next/drivers/reset/spacemit/Kconfig

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/spacemit/Kconfig`
- Purpose: Kconfig menu for SpacemiT reset support, split into common auxiliary infrastructure plus K1/K3 SoC drivers.
- Key symbols/config: `RESET_SPACEMIT_COMMON` selects `AUXILIARY_BUS`; `RESET_SPACEMIT_K1` and `RESET_SPACEMIT_K3` depend on corresponding CCU drivers and default to those symbols.
- Dependencies/integration: reset drivers are tightly coupled to SpacemiT CCU providers rather than standalone platform devices.
- Risks/study notes: K1/K3 reset support is effectively gated by clock-controller availability, reflecting the shared parent/auxiliary-device architecture.
