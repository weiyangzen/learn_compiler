# Research: sources/bpf-next/drivers/acpi/prmt.c

Source group: `group-001034-dc48b737b2ed`
Grouped report: `Docs/researches/groups/group-001034-dc48b737b2ed_research.md`

## `sources/bpf-next/drivers/acpi/prmt.c`
Purpose: Initializes and services ACPI Platform Runtime Mechanism (PRM) modules/handlers from the PRMT table and exposes an ACPI PlatformRtMechanism opregion handler.

Important symbols/configuration:
- Packed runtime context structs: `prm_mmio_info`, `prm_buffer`, `prm_context_buffer`.
- `struct prm_module_info` stores module GUID/revision, handler array, MMIO ranges, and an `updatable` lock bit.
- `struct prm_handler_info` stores handler GUID plus runtime VA translations of handler/static/parameter buffers.

Dependencies/integration:
- Parses ACPI `PRMT`, then resolves physical→virtual EFI runtime addresses using EFI memory descriptors.
- Installs an ACPI handler for `ACPI_ADR_SPACE_PLATFORM_RT` on `ACPI_ROOT_OBJECT`.
- Exports `acpi_prm_handler_available()` and `acpi_call_prm_handler()`.

Risks:
- `efi_pa_va_lookup()` only searches runtime EFI regions and assumes page-based containment; invalid mappings leave handlers unusable.
- PRM command state uses a boolean `updatable` without locking, so concurrency assumptions are implicit.
- The opregion handler always returns `AE_OK` and communicates errors through the shared PRM buffer status byte, which callers must understand.

Study notes:
- PRMT parsing clones module MMIO metadata into kernel memory and stores handlers in a flexible array.
- `RUN_SERVICE` uses firmware-provided ACPI parameter buffer VA, while exported `acpi_call_prm_handler()` lets kernel callers pass their own buffer pointer.
- Transaction commands model update lock/unlock state in software, not via firmware callbacks.
