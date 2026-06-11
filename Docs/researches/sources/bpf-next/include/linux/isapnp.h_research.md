# Research: sources/bpf-next/include/linux/isapnp.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/isapnp.h`
Purpose: ISA Plug and Play support header with ID-encoding macros, device/card ID table helpers, and low-level config APIs. Important symbols: `ISAPNP_VENDOR`, `ISAPNP_DEVICE`, `struct isapnp_card_id`, macros for table entries, `isapnp_present()`, config read/write helpers, procfs init/done, and compat `pnp_find_dev()`. Dependencies/config: PnP core, mod_devicetable, and `CONFIG_ISAPNP` / module build conditions. Risks/study notes: the bit-packing macros form a stable identifier encoding; most operational functions become stubs when ISA PnP is off, so callers need fallback behavior.
