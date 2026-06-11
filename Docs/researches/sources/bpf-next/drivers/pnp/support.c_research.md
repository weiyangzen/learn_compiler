# Research: sources/bpf-next/drivers/pnp/support.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/pnp/support.c`
Purpose: utility/debug layer for PnP protocol drivers.

Important symbols: `pnp_is_active()` infers activeness from first port/mem/irq/dma slots; `pnp_eisa_id_to_string()` decodes compressed EISA IDs; `pnp_resource_type_name()`, `pnp_option_priority_name()`, `dbg_pnp_show_resources()`, and `dbg_pnp_show_option()` format internal state.

Dependencies/integration: depends on `pnp_resource_type()` from `resource.c`, PnP accessors/macros from `<linux/pnp.h>`, and debug logging via `pnp_dbg()`.

Risks/study notes: comment already flags `pnp_is_active()` as unreliable because `pnp_disable_dev()` only clears auto-assigned resources; EISA decode keeps a historical 6-bit first-character quirk for compatibility, so it is not a strict spec implementation.
