# Research: sources/bpf-next/drivers/scsi/scsi_transport_sas.c

Source group: `group-003276-31eac1d2c612`
Grouped report: `Docs/researches/groups/group-003276-31eac1d2c612_research.md`

## `sources/bpf-next/drivers/scsi/scsi_transport_sas.c`
- Purpose: SAS transport-class implementation that models SAS topology in the device model: host, PHY, port, remote PHY, end device, and expander. It exposes discovery/topology data through sysfs and drives SAS-specific BSG/SMP plumbing.
- Important symbols/configuration: `struct sas_host_attrs` tracks per-host `rphy_list`, lock, BSG queue, and monotonically assigned target/expander/port IDs. `sas_attach_transport()` builds a `scsi_transport_template` plus multiple transport containers from a `struct sas_function_template`.
- Topology objects: allocation/add/remove helpers are the center of the file: `sas_phy_alloc/add/delete`, `sas_port_alloc[_num]/add/delete`, `sas_end_device_alloc`, `sas_expander_alloc`, `sas_rphy_add/remove/delete`. Sysfs links between ports and PHYs are created by `sas_port_create_link()` and torn down by `sas_port_delete_link()`.
- Protocol/device metadata: macro-generated show helpers stringify SAS enums and bitfields for device type, protocols, and link rates. Optional callbacks in `sas_function_template` control writeability/visibility of PHY speed changes, link error refresh, PHY reset, enclosure identifier, bay identifier, and SMP handling.
- Integration role: `sas_bsg_initialize()` and `sas_smp_dispatch()` provide SMP request routing over BSG queues for both hosts and remote PHYs. `sas_rphy_add()` also assigns target IDs and triggers `scsi_scan_target()` for SAS end devices that present SSP/STP/SATA targets.
- Device-behavior helpers: `sas_tlr_supported()/enable/disable/is_tlr_enabled()` use VPD data to manage transport-layer retries; `sas_ata_ncq_prio_supported()` inspects cached ATA VPD page 0x89; `sas_read_port_mode_page()` parses mode page `0x19` to populate SAS end-device timeout/LED metadata.
- Dependencies: relies on SCSI transport core, BSG, SAS transport headers, `scsi_sas_internal.h`, VPD/mode-sense helpers, and low-level SAS HBAs implementing `sas_function_template`.
- Risks: object relationships are maintained manually with list membership, sysfs links, and parent references, so teardown ordering matters; the code uses `BUG_ON()` in several integrity checks. A concrete visible edge case is `sas_rphy_add()`: it sets `parent->rphy = rphy` before `device_add()`, and on `device_add()` failure that parent pointer is not cleared here.
- Study notes: the conceptual split is “local PHY/port graph” vs “remote device/rphy graph.” `sas_attach_transport()` is the best entry point for understanding how optional low-level capabilities become sysfs-visible attributes.
