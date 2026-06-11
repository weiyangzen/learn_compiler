# Research: sources/bpf-next/drivers/pnp/card.c

Source group: `group-003098-0dba151fa47d`
Grouped report: `Docs/researches/groups/group-003098-0dba151fa47d_research.md`

## `sources/bpf-next/drivers/pnp/card.c`
Purpose: support for multi-function PnP cards and card drivers that acquire logical subdevices through a `pnp_card_link`. Important symbols: `match_card()`, `card_probe()`, `pnp_alloc_card()`, `pnp_add_card()`, `pnp_request_card_device()`, and the suspend/resume wrappers that translate from device-level to card-driver callbacks. Dependencies/integration: builds on generic `pnp_dev` registration and `pnp_bus_type.probe()` to bind per-card logical devices only after the whole card is registered. Risks/study notes: `card_probe()` reports many failures as “0” rather than a propagated error, so callers cannot distinguish no-match from failed attach; driver remove handling relies on swapping `drv->link.remove` between two helper functions.
