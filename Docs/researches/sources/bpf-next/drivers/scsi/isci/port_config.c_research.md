# Research: sources/bpf-next/drivers/scsi/isci/port_config.c

Source group: `group-003214-3261b755b446`
Grouped report: `Docs/researches/groups/group-003214-3261b755b446_research.md`

## `sources/bpf-next/drivers/scsi/isci/port_config.c`
- Purpose: implements the port-configuration agent for both manual (`MPC`) and automatic (`APC`) port formation, including validation of SAS-address-based grouping and timer-driven deferred configuration.
- Important symbols: `sci_port_configuration_agent_initialize()`, `sci_port_configuration_agent_construct()`, `sci_mpc_agent_validate_phy_configuration()`, `sci_apc_agent_validate_phy_configuration()`, `sci_apc_agent_configure_ports()`, `sci_port_configuration_agent_find_port()`, and timer handlers `mpc_agent_timeout()` / `apc_agent_timeout()`.
- Configuration logic: manual mode uses OEM `phy_mask` assignments and requires all PHYs in a port to share the same local SAS address; automatic mode derives legal port ranges from contiguous identical SAS addresses and waits up to `SCIC_SDS_APC_WAIT_LINK_UP_NOTIFICATION` before resolving ambiguous membership.
- Dependencies: depends on `host.h`, `isci_host.port_agent`, OEM parameters, `sci_port_*` APIs, timer helpers, and PHY SAS-address accessors.
- Integration role: runs above individual PHY link events and below port state machines. It decides which `isci_port` receives a PHY, then delegates actual activation/deactivation to `sci_port_add_phy()`, `sci_port_remove_phy()`, `sci_port_link_up()`, and `sci_port_link_down()`.
- Risks: correctness depends on SCU-specific legal port topologies and strict SAS-address comparisons. Ambiguity resolution is timer-based, so ordering/race issues are possible when multiple PHYs link up/down quickly. The code assumes only visible ports in `logical_port_entries`; wrong initialization there would silently skew matching.
- Study notes: compare the MPC and APC handlers side by side. MPC mostly validates static topology, while APC is a small policy engine that balances “wait for wider port” vs “commit narrow port now.”
