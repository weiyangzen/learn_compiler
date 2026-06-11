# Research: sources/bpf-next/drivers/usb/dwc3/ulpi.c

Source group: `group-003412-80c6ed1359e2`
Grouped report: `Docs/researches/groups/group-003412-80c6ed1359e2_research.md`

## `sources/bpf-next/drivers/usb/dwc3/ulpi.c`
- Purpose: DWC3 ULPI PHY access layer using the controller’s `GUSB2PHYACC` register interface.
- Important symbols/configuration: `dwc3_ulpi_busyloop()`, `dwc3_ulpi_read()`, `dwc3_ulpi_write()`, `dwc3_ulpi_init()/exit()`, `DWC3_ULPI_ADDR()`, and vendor detection for Microchip USB3340 enabling `dwc->enable_usb2_transceiver_delay`.
- Dependencies: ULPI core APIs, delay helpers, `core.h` and `io.h`.
- Integration role: registers `struct ulpi_ops` so higher layers can access an attached ULPI PHY through DWC3 hardware.
- Risks: polling-based completion with suspend-state handling is timing-sensitive; bad PHY/register responses return `-ETIMEDOUT`. Only a very small set of vendor-specific behavior is recognized.
- Study notes: the extended-address encoding macro and the `SUSPHY` sleep-before-access behavior are the key hardware details here.
