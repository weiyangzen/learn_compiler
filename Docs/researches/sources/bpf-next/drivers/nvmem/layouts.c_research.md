# Research: sources/bpf-next/drivers/nvmem/layouts.c

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvmem/layouts.c`
Purpose: implements the dedicated `nvmem-layout` bus and device lifecycle that lets parsers attach to provider-local `nvmem-layout` DT nodes.

Important symbols: `nvmem_layout_bus_type`, `__nvmem_layout_driver_register()`, `nvmem_layout_create_device()`, `of_nvmem_layout_get_container()`, `nvmem_populate_layout()`, and `nvmem_destroy_layout()`.

Dependencies/integration: called from `core.c` during provider registration. Layout drivers in `layouts/` bind against the synthetic layout device rather than the original provider.

Risks/study notes: only one layout device is populated per provider; `fixed-layout` is explicitly skipped because `core.c` parses it directly. OF populated flags are set/cleared manually, so teardown symmetry matters.
