# Research: sources/bpf-next/drivers/message/fusion/mptsas.h

Source group: `group-002283-8855a68c4720`
Grouped report: `Docs/researches/groups/group-002283-8855a68c4720_research.md`

## `sources/bpf-next/drivers/message/fusion/mptsas.h`
- Purpose: private data model for the SAS layer. It defines the queued event payloads, hotplug action enum, firmware-to-OS device mapping cache, and the in-memory topology objects used by `mptsas.c`.
- Important symbols/configuration: `enum mptsas_hotplug_action`; `struct fw_event_work` for delayed firmware-event processing; `struct mptsas_devinfo`, `mptsas_phyinfo`, `mptsas_portinfo`, `mptsas_portinfo_details`, `mptsas_enclosure` for topology state; `struct mptsas_device_info` for persistent FW/OS/RAID mapping; `struct mptsas_target_reset_event` for serialized target resets.
- Dependencies: relies on types from the MPT firmware headers (`EVENT_DATA_SAS_DEVICE_STATUS_CHANGE`, `MPT_ADAPTER`) and Linux SCSI/SAS types (`struct sas_phy`, `sas_rphy`, `sas_port`, `scsi_target`, `scsi_device`, `list_head`, `delayed_work`).
- Integration role: these structs are the contract between discovery/config-page parsing, event processing, and SCSI/SAS object management. `mptsas.c` stores almost all dynamic state in these types.
- Risks: several structures embed both firmware identities and Linux transport objects, so stale pointers or partially refreshed mappings are a real hazard; `phy_bitmask` is explicitly limited by comment to current-width assumptions; flags like `is_hidden_raid_component`, `is_cached`, and `sas_port_add_phy` make behavior highly stateful.
- Study notes: `mptsas_devinfo` models firmware facts, `mptsas_device_info` models cached mapping/history, and `mptsas_phyinfo`/`mptsas_portinfo_details` bridge those facts into Linux SAS transport objects.
