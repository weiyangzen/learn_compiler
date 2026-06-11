# Research: sources/bpf-next/drivers/bluetooth/Kconfig

Source group: `group-001071-e77b85f73b7f`
Grouped report: `Docs/researches/groups/group-001071-e77b85f73b7f_research.md`

## `sources/bpf-next/drivers/bluetooth/Kconfig`
- Purpose: build-time configuration menu for Bluetooth transport/device drivers under `drivers/bluetooth`.
- Important symbols/configuration: top-level transport selections include `BT_HCIBTUSB`, `BT_HCIBTSDIO`, `BT_HCIUART`, multiple UART protocol toggles (`BT_HCIUART_H4`, `..._3WIRE`, `..._BCM`, `..._QCA`, etc.), firmware helper drivers (`BT_ATH3K`, `BT_BCM`, `BT_RTL`, `BT_MTK`, `BT_QCA`, `BT_INTEL`), and bus-specific device drivers like `BT_HCIBCM203X`, `BT_HCIBFUSB`, `BT_HCIBPA10X`, `BT_HCIBLUECARD`, `BT_HCIBT3C`.
- Dependencies: USB, MMC, PCI, PCMCIA, TTY, `SERIAL_DEV_BUS`, `GPIOLIB`, `FW_LOADER`, `NVMEM`, `POWER_SEQUENCING`, etc.; several symbols `select` helper libraries or vendor support modules.
- Integration role: this file controls which objects from the Makefile are built and which helper libraries become link dependencies; it also encodes transport/vendor relationships, e.g. `BT_HCIBTUSB_BCM` selecting `BT_BCM`.
- Risks: many options are coupled through `depends on` and `select`; a wrong config can silently exclude protocol files from composite drivers such as `hci_uart`; default settings vary, so feature presence differs substantially by build.
- Study notes: read this together with the Makefile; Kconfig defines feature topology, while the Makefile shows how those toggles map to compilation units.
