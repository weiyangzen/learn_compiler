# Research: sources/bpf-next/drivers/scsi/isci/port.h

Source group: `group-003214-3261b755b446`
Grouped report: `Docs/researches/groups/group-003214-3261b755b446_research.md`

## `sources/bpf-next/drivers/scsi/isci/port.h`
- Purpose: public definition of `struct isci_port`, port state enums, not-ready reasons, and the exported port API used by host/PHY/device code.
- Important symbols: `struct isci_port`, `enum sci_port_states`, `enum sci_port_not_ready_reason_code`, `struct sci_port_properties`, `SCIC_SDS_DUMMY_PORT`, `PF_NOTIFY`, `PF_RESUME`, and `sci_port_active_phy()`.
- Configuration/ABI details: `PORT_STATES` macro generates both string tables and enum values; `struct isci_port` embeds MMIO register pointers, timer/state-machine objects, dummy scheduler workaround state (`reserved_tag`, `reserved_rni`), and per-port PHY table.
- Dependencies: includes `libsas`, `isci.h`, `sas.h`, and `phy.h`; exported prototypes are consumed by port config, remote device, and host/controller code.
- Integration role: the header defines the contract between link/port orchestration and higher layers such as remote-device management and libsas callbacks.
- Risks: header/source drift is visible. `port.c` defines `static void sci_port_bcn_enable(struct isci_port *)`, but the header declares `void isci_port_bcn_enable(struct isci_host *, struct isci_port *);` which suggests either stale API or another wrapper expected elsewhere. `isci_host` and `owning_controller` are both present in `struct isci_port`, which invites inconsistent access patterns.
- Study notes: use this file as the map for state names and field semantics before reading `port.c`; most behavior hangs off `active_phy_mask`, `started_request_count`, and the embedded state machine.
