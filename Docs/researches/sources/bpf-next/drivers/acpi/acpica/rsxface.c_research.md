# Research: sources/bpf-next/drivers/acpi/acpica/rsxface.c

Source group: `group-001027-6375e2bfe359`
Grouped report: `Docs/researches/groups/group-001027-6375e2bfe359_research.md`

## `sources/bpf-next/drivers/acpi/acpica/rsxface.c`
Purpose: exported public resource-manager interfaces for callers of ACPICA.

Important symbols/configuration:
- Validation helper: `acpi_rs_validate_parameters`.
- Exported getters/setters: `acpi_get_irq_routing_table`, `acpi_get_current_resources`, `acpi_get_possible_resources`, `acpi_set_current_resources`, `acpi_get_event_resources`.
- Helpers/utilities: `acpi_resource_to_address64`, `acpi_get_vendor_resource`, `acpi_walk_resource_buffer`, `acpi_walk_resources`.
- Internal matcher: `acpi_rs_match_vendor_resource`.

Dependencies:
- Uses method helpers from `rsutils.c`.
- Resource walking depends on internal list format built by `rscreate.c`.
- Device-handle validation uses namespace helpers.

Integration role:
- This is the API boundary between ACPICA internals and consumers needing resource templates or walking firmware resources.

Risks:
- Public walkers depend on valid internal list formatting; buffer corruption or malformed firmware that slips through lower layers would surface here.
- `acpi_resource_to_address64` only handles address16/32/64, not extended address64.
- Vendor-resource matching assumes vendor payload conforms to typed UUID layout when `resource->type == VENDOR`.

Study notes:
- `acpi_walk_resources` is the high-level convenience path: fetch `_CRS/_PRS/_AEI/_DMA`, then iterate each internal descriptor with a callback.
- `acpi_get_vendor_resource` is implemented as a walk over standard resources rather than a separate parser.
