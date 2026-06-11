# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbe/devlink/devlink.c

Source group: `group-002518-4dada6fe5775`
Grouped report: `Docs/researches/groups/group-002518-4dada6fe5775_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/devlink/devlink.c`
- Purpose: devlink support for `ixgbe`, centered on firmware version reporting, flash update exposure, and E610 firmware activation via EMP reset.
- Important symbols: `ixgbe_info_ctx`, `ixgbe_devlink_info_get`, `ixgbe_set_ctx_dev_caps`, `ixgbe_devlink_reload_empr_start`, `ixgbe_devlink_reload_empr_finish`, `ixgbe_allocate_devlink`, `ixgbe_devlink_register_port`.
- Configuration/data flow: builds running/stored version strings for DSN, board ID, OROM, ETRACK, FW API/build, NVM, netlist; only E610 gets the extended capability/pending-update path.
- Dependencies: devlink core APIs, firmware/NVM helper APIs (`ixgbe_discover_dev_caps`, inactive image version getters, EMP trigger, firmware refresh), PCI DSN, `ixgbe_adapter` devlink fields from `ixgbe.h`.
- Integration role: maps low-level firmware metadata into standardized devlink info/reload operations and creates the physical `devlink_port`.
- Risks: many operations degrade quietly when inactive-version reads fail by clearing pending flags; reload path depends on EMP reset availability and polling FWSM for readiness; behavior is strongly MAC-type-specific.
- Study notes: `ixgbe_devlink_info_get` is the main entry point; follow the E610 branches to understand new firmware-management support vs legacy reporting.
