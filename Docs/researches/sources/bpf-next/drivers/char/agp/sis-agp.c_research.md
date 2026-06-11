# Research: sources/bpf-next/drivers/char/agp/sis-agp.c

Source group: `group-001082-1326850bae7a`
Grouped report: `Docs/researches/groups/group-001082-1326850bae7a_research.md`

## `sources/bpf-next/drivers/char/agp/sis-agp.c`
- Purpose: SiS AGPGART host-bridge driver with optional delayed enable workaround and optional AGP3 generic path selection.
- Important symbols: module params `agp_sis_force_delay` and `agp_sis_agp_spec`; `sis_fetch_size()`, `sis_configure()`, `sis_tlbflush()`, `sis_delayed_enable()`; mutable global `sis_driver`; `sis_get_driver()` capability/version switch.
- Dependencies: generic AGP helpers, `agp3_generic_*` functions from `generic.c`, PCI config space, and SiS device IDs.
- Integration role: mostly a thin register-programming layer over the generic AGP backend, with runtime mutation to switch between SiS-specific AGP2-style handling and generic AGP3 handling.
- Risks: `sis_driver` is modified globally at probe time, so multiple SiS bridges with different quirks would share mutable driver state; delayed-enable workaround is heuristic and user-overridable; resume calls the currently mutated global `sis_driver.configure()`.
- Study notes: focus on `sis_get_driver()` to understand how version probing and module params change the implementation path.
