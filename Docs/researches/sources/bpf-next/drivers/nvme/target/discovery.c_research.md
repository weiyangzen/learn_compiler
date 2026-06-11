# Research: sources/bpf-next/drivers/nvme/target/discovery.c

Source group: `group-002936-0a7358c354d9`
Grouped report: `Docs/researches/groups/group-002936-0a7358c354d9_research.md`

## `sources/bpf-next/drivers/nvme/target/discovery.c`
- Purpose: implements the NVMe-oF discovery subsystem and discovery-controller command handling.
- Important symbols/config:
  - Globals: `nvmet_disc_subsys`, `nvmet_genctr`.
  - Change notification helpers: `nvmet_port_disc_changed`, `nvmet_subsys_disc_changed`, referral enable/disable.
  - Discovery command execution: `nvmet_execute_disc_get_log_page`, `nvmet_execute_disc_identify`, feature get/set handlers.
  - Parsing: `nvmet_parse_discovery_cmd`, `nvmet_discovery_cmd_data_len`.
- Dependencies:
  - Discovery log/page structures, `nvmet_host_allowed`, config semaphore, AEN helpers, transport `discovery_chg` callback.
- Integration role:
  - Builds discovery log entries from current port/subsystem/referral configuration.
  - Sends discovery-change AENs to discovery controllers and optional transport-specific notifications.
  - Initializes the synthetic discovery subsystem at module startup.
- Risks:
  - Discovery output is generated under `nvmet_config_sem`; callers mutating port/subsystem topology must respect the same locking.
  - Host visibility filtering is embedded in log construction and change notification, so access-control bugs directly affect discovery exposure.
- Study notes:
  - `discovery_log_entries()` and `nvmet_format_discovery_entry()` show exactly what topology data is surfaced.
  - Referral handling is small but important: referrals are just extra discovery entries backed by `port->referrals`.
