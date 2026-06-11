# Research: sources/bpf-next/drivers/edac/al_mc_edac.c

Source group: `group-001278-0dc5896f3241`
Grouped report: `Docs/researches/groups/group-001278-0dc5896f3241_research.md`

## `sources/bpf-next/drivers/edac/al_mc_edac.c`
- Purpose: EDAC memory-controller driver for Amazon Annapurna Labs MC hardware, handling correctable and uncorrectable ECC events from MMIO registers.
- Important symbols: register layout is defined by `AL_MC_ECC_*` offsets and `FIELD_GET` masks; `handle_ce()` and `handle_ue()` read count/address/syndrome registers, clear hardware status, format a message, and call `edac_mc_handle_error()`.
- Dependencies: platform MMIO via `devm_platform_ioremap_resource`, DT IRQ lookup by name (`"ue"`, `"ce"`), EDAC MC allocation (`edac_mc_alloc`, `edac_mc_add_mc`), and scrub reporting via `get_scrub_mode()`.
- Integration role: supports mixed interrupt/polling operation. If either IRQ is missing, it sets global `edac_op_state = EDAC_OPSTATE_POLL` and installs `mci->edac_check`; otherwise it runs interrupt-driven.
- Risks: `edac_op_state` is global EDAC state, so partial-IRQ fallback affects how this driver presents itself. Error localization is message-only: `edac_mc_handle_error()` is invoked with page/channel/topology coordinates zeroed or `-1`, so higher-level consumers get limited physical placement.
- Study notes: the driver models a single chip-select layer of size 1 and initializes only the first `dimm_info`, which reflects a coarse-grained controller view rather than full DIMM topology.
