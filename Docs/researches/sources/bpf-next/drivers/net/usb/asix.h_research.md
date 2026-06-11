# Research: sources/bpf-next/drivers/net/usb/asix.h

Source group: `group-002706-ccdae04d2a05`
Grouped report: `Docs/researches/groups/group-002706-ccdae04d2a05_research.md`

## `sources/bpf-next/drivers/net/usb/asix.h`
- Purpose: shared definitions and prototypes for the ASIX AX8817x/AX88772/AX88178 family driver set.
- Important symbols/configuration: command/register constants (`AX_CMD_*`, `AX_MEDIUM_*`, `AX_RX_CTL_*`, GPIO bits); small shared state containers `struct asix_data`, `struct asix_rx_fixup_info`, `struct asix_common_private`; exported helper APIs for USB commands, MDIO, multicast, EEPROM, MAC address, RX/TX fixups.
- Dependencies/integration/risk/study notes: this is the contract between [asix_common.c](/home/sansha/Github/learn_compiler/sources/bpf-next/drivers/net/usb/asix_common.c), [asix_devices.c](/home/sansha/Github/learn_compiler/sources/bpf-next/drivers/net/usb/asix_devices.c), and [ax88172a.c](/home/sansha/Github/learn_compiler/sources/bpf-next/drivers/net/usb/ax88172a.c), plus usbnet/phylib/phylink. Risk centers on reused scratch storage in `dev->data` and shared state layouts that multiple device variants depend on.
