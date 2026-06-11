# Research: sources/bpf-next/include/linux/msi_api.h

Source group: `group-003788-99ed5c8cc96b`
Grouped report: `Docs/researches/groups/group-003788-99ed5c8cc96b_research.md`

## `sources/bpf-next/include/linux/msi_api.h`
- Driver-facing minimal MSI lookup API, separated from the heavier internal MSI core.
- Important symbols: domain IDs (`MSI_DEFAULT_DOMAIN`), `union msi_instance_cookie`, `struct msi_map`, `MSI_ANY_INDEX`, `msi_domain_get_virq()`, and wrapper `msi_get_virq()`.
- Integration role: lets drivers query Linux IRQ numbers by MSI index without depending on `struct msi_desc` internals.
- Risks/study notes: the split from `msi.h` is intentional API hygiene. `struct msi_map.index` doubles as either a valid index or negative error code, so callers must not treat it as unsigned blindly.
