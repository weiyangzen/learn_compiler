# Research: sources/bpf-next/drivers/media/cec/platform/seco/seco-cec.c

Source group: `group-002100-51e890370f96`
Grouped report: `Docs/researches/groups/group-002100-51e890370f96_research.md`

## `sources/bpf-next/drivers/media/cec/platform/seco/seco-cec.c`
- Purpose: CEC driver for SECO x86 boards using a board microcontroller accessed over Intel Braswell SMBus I/O ports; optionally also exposes IR receive.
- Important symbols: `smb_word_op` SMBus transaction engine, `secocec_adap_enable/log_addr/transmit`, `secocec_tx_done`, `secocec_rx_done`, optional IR helpers under `CONFIG_CEC_SECO_RC`, DMI-based HDMI device lookup, ACPI/GPIO IRQ setup, suspend/resume ops.
- Dependencies/integration: raw port I/O (`inb/outb`), ACPI companion, GPIO IRQ, DMI product matching, PCI bus device lookup for HDMI connector info, CEC notifier, optional rc-core.
- Risks: `secocec_adap_transmit()` packs payload two bytes at a time but unconditionally reads `payload_msg[i + 1]`, so odd-length payloads can read past the end. DMI table is extremely narrow (`SECO` / `UDOO x86` / specific PCI devname / `Port B`). Resource management depends on `request_muxed_region()`/`release_region()` around fixed SMBus I/O ports.
- Study notes: firmware version gate (`SECOCEC_LATEST_FW`) is enforced at probe. Input port HDMI device is not described via DT/ACPI phandle; it is inferred from DMI plus PCI device name.
