# Research: sources/bpf-next/drivers/usb/host/fhci-hub.c

Source group: `group-003433-5105d09b5672`
Grouped report: `Docs/researches/groups/group-003433-5105d09b5672_research.md`

## `sources/bpf-next/drivers/usb/host/fhci-hub.c`
- Purpose: virtual root-hub and port-power/reset/transceiver control for FHCI.
- Important symbols/config: `root_hub_des[]`, `fhci_config_transceiver()`, `fhci_port_disable()`, `fhci_port_enable()`, `fhci_io_port_generate_reset()`, `fhci_port_reset()`, `fhci_hub_status_data()`, `fhci_hub_control()`. GPIO roles are `GPIO_POWER` and `GPIO_SPEED`; port states come from `enum fhci_port_status`.
- Dependencies: FHCI core state from `struct fhci_hcd`/`fhci_usb`, GPIO API, QE dedicated-pin switching, USB hub request constants, SOF timer helpers, and scheduler/connection interrupt helpers.
- Integration role: exposes the HCD root-hub callbacks, translating USB hub-class requests into FHCI internal state transitions and GPIO/pin operations. It is the boundary between USB core hub logic and the board-specific transceiver wiring.
- Risks/study notes: `fhci_hub_control()` mutates `vroot_hub->feature` with `&=`/`|=` on bit positions derived from `wValue`; that behavior is unusual and worth checking against intended bitmap semantics. Port reset/power sequencing is timing-sensitive (`mdelay(5)`), and several paths stop/start SOF or interrupts while holding the HCD lock.
