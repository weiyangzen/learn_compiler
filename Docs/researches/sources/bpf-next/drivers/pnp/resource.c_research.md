# Research: sources/bpf-next/drivers/pnp/resource.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/pnp/resource.c`
Purpose: core PnP resource/option management for legacy IRQ/DMA/IO/MEM resources. It builds `pnp_option` entries (`pnp_register_*_resource()`), owns current resource lists (`pnp_add_*_resource()`, `pnp_get_resource()`), validates candidate allocations (`pnp_check_*()`), and parses boot-time reserve knobs via `__setup("pnp_reserve_*=")`.

Important symbols/config: global reserve arrays `pnp_reserve_irq/dma/io/mem`; helpers `pnp_build_option()`, `pnp_new_resource()`, `pnp_resource_type()`, `pnp_possible_config()`, `pnp_range_reserved()`. `CONFIG_PCI` adds ISA IRQ penalization and PCI legacy-IDE IRQ conflict detection; `CONFIG_ISA_DMA_API` gates DMA validation.

Dependencies/integration: uses kernel resource claim APIs (`request_region`, `request_mem_region`, `request_irq`, `request_dma`), PnP device iteration (`pnp_for_each_dev`), PCI/libata helpers, and per-device `dev->options` / `dev->resources` lists.

Risks/study notes: validation is intentionally legacy-biased and hard-codes IRQ 0-15 and DMA 0-7 rules; `cannot_compare()` ignores disabled resources, but `pnp_range_reserved()` does not skip them; `pnp_possible_config()` only accepts exact start/size or bitmap membership, not wider range reasoning.
