# Research: sources/bpf-next/drivers/usb/host/ohci-ps3.c

Source group: `group-003435-0f437c124afd`
Grouped report: `Docs/researches/groups/group-003435-0f437c124afd_research.md`

## `sources/bpf-next/drivers/usb/host/ohci-ps3.c`
- PS3 system-bus OHCI driver, handling hypervisor device open/close, DMA/MMIO region setup, IRQ binding, and PS3-specific root-hub init quirks.
- Important symbols/config: `ps3_ohci_hc_reset()`, `ps3_ohci_hc_start()`, `ps3_ohci_hc_driver`, `ps3_ohci_probe()/remove()`, and conditional registration via `firmware_has_feature(FW_FEATURE_PS3_LV1)`.
- Dependencies/integration: depends on PS3 firmware/bus APIs, uses `OHCI_QUIRK_BE_MMIO`, and manually builds the HCD instead of using the generic override helper. Risks/study notes: multi-step error unwinding across HV, DMA, MMIO, IRQ, and HCD setup is complex; root-hub register preprogramming before `ohci_run()` is PS3-specific behavior to preserve.
