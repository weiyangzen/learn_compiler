# Research: sources/bpf-next/drivers/usb/chipidea/host.c

Source group: `group-003400-8f4f75bacc63`
Grouped report: `Docs/researches/groups/group-003400-8f4f75bacc63_research.md`

## `sources/bpf-next/drivers/usb/chipidea/host.c`
- Purpose: ChipIdea host-role implementation using an EHCI HCD with controller-specific overrides, VBUS/regulator handling, suspend quirks, and DMA-alignment workarounds.
- Important symbols: `ehci_ci_portpower()`, `ehci_ci_reset()`, `ehci_ci_overrides`, `host_start()/stop()`, `ci_ehci_hub_control()`, `ci_ehci_bus_suspend()`, aligned-buffer helpers, `ci_hdrc_host_init()`, `ci_hdrc_host_driver_init()`.
- Dependencies/integration: plugs into EHCI core via `ehci_init_driver()`, uses ChipIdea register helpers and platform flags, and registers the host role in `ci->roles`.
- Risks/study notes: the aligned-DMA path wraps URBs lacking 4-byte alignment and copies buffers on map/unmap, which is important for platforms using `CI_HDRC_REQUIRES_ALIGNED_DMA`. Host suspend logic contains controller-specific timing workarounds for resume/SOF behavior and HSIC wake settings.
