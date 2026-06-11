# Research: sources/bpf-next/drivers/usb/host/ehci-platform.c

Source group: `group-003432-bf1bc67d02f5`
Grouped report: `Docs/researches/groups/group-003432-bf1bc67d02f5_research.md`

## `sources/bpf-next/drivers/usb/host/ehci-platform.c`
- Purpose/key symbols: Generic platform EHCI glue using `usb_ehci_pdata` plus DT defaults; `ehci_platform_reset()` applies platform pre-setup, caps offset, watchdog suppression, and Broadcom FIFO threshold programming, while probe handles clocks, reset controls, endianness flags, TT presence, resume-reset policy, async suspend, and optional R-Car Gen3 “quirk poll” recovery via timer/workqueue. Private state is `struct ehci_platform_priv`.
- Dependencies/integration/risks: Integrates broadly with DT/ACPI, reset/clock frameworks, `usb_ehci_pdata`, companion-device lookup, and PM runtime/state restoration. Main risks are many behavior branches from DT booleans, clock ownership via raw `of_clk_get()/clk_put()`, and the R-Car recovery logic forcibly detaching/reattaching the companion controller, which is invasive but deliberate.
