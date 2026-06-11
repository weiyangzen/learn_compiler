# Research: sources/bpf-next/drivers/thunderbolt/acpi.c

Source group: `group-003368-f77714e8f2b3`
Grouped report: `Docs/researches/groups/group-003368-f77714e8f2b3_research.md`

## `sources/bpf-next/drivers/thunderbolt/acpi.c`
- Purpose: ACPI integration for Thunderbolt/USB4, including device-link creation, native-control policy queries, retimer power control via `_DSM`, and ACPI companion matching.
- Important symbols: `tb_acpi_add_links()`, `tb_acpi_is_native()`, tunneling policy helpers (`tb_acpi_may_tunnel_*`, `tb_acpi_is_xdomain_allowed()`), retimer power helpers `tb_acpi_power_on_retimers()` / `_off_`, ACPI bus hooks `tb_acpi_find_companion()` / `tb_acpi_setup()`, registration via `tb_acpi_init()/exit()`.
- Dependencies: ACPI, runtime PM, and Thunderbolt core types from `tb.h`; uses ACPI `_DSM` GUID `e0053122-795b-4122-8a5e-57be1d26acb3` for retimer online state.
- Integration role: lets the Thunderbolt driver align Linux device hierarchy with firmware objects and obey platform policy on native control and tunneling.
- Risks: `tb_acpi_add_link()` compares referenced `fwnode` identity exactly; mismatched firmware references silently skip links. Retimer power control returns `-EBUSY` when the port is in non-USB4/TBT mode, so callers must treat that as a legitimate state rather than a hard failure.
- Study notes: companion lookup mirrors USB4 topology: host router `_ADR==0`, downstream ports under it, device routers under DFPs, and USB4 port devices matched by their adapter numbers.
