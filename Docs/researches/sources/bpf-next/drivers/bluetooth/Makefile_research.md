# Research: sources/bpf-next/drivers/bluetooth/Makefile

Source group: `group-001071-e77b85f73b7f`
Grouped report: `Docs/researches/groups/group-001071-e77b85f73b7f_research.md`

## `sources/bpf-next/drivers/bluetooth/Makefile`
- Purpose: maps Bluetooth Kconfig symbols to driver objects and composite module object lists.
- Important symbols/configuration: one-to-one module mappings such as `obj-$(CONFIG_BT_HCIBFUSB) += bfusb.o`; helper/vendor objects like `obj-$(CONFIG_BT_BCM) += btbcm.o`; composite builds `btmrvl-y := ...` and `hci_uart-y := ...` with protocol files appended conditionally.
- Dependencies: relies entirely on Kconfig symbols defined in the sibling `Kconfig`; `hci_uart` composition reflects protocol feature toggles and serdev support.
- Integration role: the build graph here explains linkage boundaries: e.g. `btintel_pcie.o` links with `btintel.o`, while `hci_uart.o` is a stitched module from multiple protocol files.
- Risks: protocol support can disappear from `hci_uart` without obvious source changes if config toggles change; helper libraries like `btbcm.o` are built independently and shared by multiple transports.
- Study notes: use this file to answer “where does this `.c` get pulled in?” and “is this code a standalone driver or a helper linked into others?”
