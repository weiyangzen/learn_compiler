# Research: sources/bpf-next/drivers/bluetooth/hci_bcm.c

Source group: `group-001075-ce328674e59c`
Grouped report: `Docs/researches/groups/group-001075-ce328674e59c_research.md`

## `sources/bpf-next/drivers/bluetooth/hci_bcm.c`
- Purpose: Broadcom UART HCI transport driver covering classic tty/ldisc and `serdev` attachment, plus platform power/resource management for ACPI/DT-described chips.
- Important symbols: `struct bcm_device` holds platform resources and policy knobs; `struct bcm_data` is per-open transport state; `bcm_proto` registers the HCI UART protocol; `bcm_set_baudrate()` issues Broadcom VSCs `0xfc45` and `0xfc18`; `bcm_setup()` sequences `btbcm_initialize()` / optional firmware load / PCM params / `btbcm_finalize()`.
- Configuration and match data: ACPI IDs in `bcm_acpi_match`, OF compatibles in `bcm_bluetooth_of_match`, per-chip quirks via `struct bcm_device_data` (`no_early_set_baudrate`, `drive_rts_on_open`, `no_uart_clock_set`, `max_autobaud_speed`, `max_speed`), and module param `irq_polarity`.
- Dependencies: Linux GPIO/clk/regulator/PM/ACPI/OF/serdev/platform APIs, Bluetooth core/HCI UART layer, and Broadcom helpers from `btbcm.h`.
- Integration role: Bridges board resources to the generic UART transport; powers hardware, manages runtime PM wake IRQs, configures controller baudrate and sleep mode, and hands H4-framed traffic to `h4_recv_buf()`.
- Risks: Heavy state coupling between global `bcm_device_list`, open/close paths, and PM callbacks; error unwinding in `bcm_gpio_set_power()` is nontrivial; behavior depends on firmware/ACPI quirks and platform-specific GPIO ordering; IRQ/runtime-PM is silently disabled on known-bad DMI systems.
- Study notes: Read this alongside `hci_ldisc.c` for protocol lifecycle, `hci_h4.c` for receive framing, and `btbcm` helpers for firmware/PCM/address handling. Pay attention to the two probe models: `platform_driver` for resource ownership and `serdev_device_driver` for direct UART devices.
