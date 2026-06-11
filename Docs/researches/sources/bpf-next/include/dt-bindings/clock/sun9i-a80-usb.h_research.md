# Research: sources/bpf-next/include/dt-bindings/clock/sun9i-a80-usb.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/sun9i-a80-usb.h`
Purpose: USB-subsystem clock IDs for A80. Important symbols: HCI bus clocks, OHCI functional clocks, USB PHY/HSIC clocks, and a shared `CLK_USB_HSIC`. Dependencies/integration: separate provider for USB clock control. Risks/study: the mix of bus, PHY, OHCI, and HSIC clocks implies multi-clock consumers; wrong ID choice can power only part of the controller path.
