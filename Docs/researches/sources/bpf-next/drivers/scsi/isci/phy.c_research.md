# Research: sources/bpf-next/drivers/scsi/isci/phy.c

Source group: `group-003213-8d8987deb794`
Grouped report: `Docs/researches/groups/group-003213-8d8987deb794_research.md`

## `sources/bpf-next/drivers/scsi/isci/phy.c`
- Purpose: PHY-level implementation for `isci`: hardware register initialization, PHY start/stop/reset state machines, SAS/SATA link training, unsolicited frame handling, power-consumption gating, protocol detection, SAS address setup, and libsas PHY control callbacks.
- Important symbols/configuration: `sci_phy_link_layer_initialization()` programs link-layer identity, SAS addresses, link rates, SSC, timeout registers, and parity-correct PHY capabilities; `sci_phy_event_handler()` is the core event-driven substate machine for SAS vs SATA bring-up; `sci_phy_frame_handler()` consumes IAF and signature FIS unsolicited frames; `isci_phy_control()` exports reset/disable/get-events operations to libsas.
- Dependencies: depends on `host.h` for controller callbacks and power control, `phy.h` for state definitions, event-code/register macros, option ROM data for SAS addresses and SSC policy, and unsolicited frame services from host/UF code.
- Integration role: this file converts low-level SCU link events into higher-level controller/port/device state transitions. Controller startup in `host.c` eventually fans into `sci_phy_start()`, and ready/reset/link-down behavior feeds back into ports and libsas.
- Risks:
  - The start path is highly event-order dependent; many states explicitly handle “wrong protocol first” cases by switching training paths.
  - Hardware-specific A0/B0/C0/C1 behavior and SSC programming are revision-sensitive.
  - Timeouts (`SCIC_SDS_SIGNATURE_FIS_TIMEOUT`, `SCIC_SDS_SATA_LINK_TRAINING_TIMEOUT`) are central to recovery; badly tuned values can cause false restarts or slow discovery.
  - Broadcast-change handling can defer notifications until a PHY is assigned to a non-dummy port, so port association bugs can hide topology events.
- Study notes: read the state tables and `sci_phy_event_handler()` together. The main mental model is: stop engine -> start OOB -> detect SAS/SATA -> await speed/frame/power gates -> enter `SCI_PHY_READY` -> route events/reset from there.
