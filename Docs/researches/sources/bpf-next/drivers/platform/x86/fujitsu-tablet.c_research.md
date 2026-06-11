# Research: sources/bpf-next/drivers/platform/x86/fujitsu-tablet.c

Source group: `group-003083-45c2ee515341`
Grouped report: `Docs/researches/groups/group-003083-45c2ee515341_research.md`

## `sources/bpf-next/drivers/platform/x86/fujitsu-tablet.c`
Purpose: low-level Fujitsu tablet extras driver using direct I/O ports and IRQs to report hardware buttons plus dock/tablet-mode switches. Important symbols are the DMI-selected 16-entry keymaps, quirk bits controlling dock/tablet inversion, raw register helpers (`fujitsu_read_register()`, `fujitsu_ack()`), `fujitsu_send_state()`, and `fujitsu_interrupt()`. Dependencies are ACPI resource walking, direct port I/O, request_region/request_irq, DMI, and the input subsystem. Integration role: on probe it extracts IRQ and I/O resources from the ACPI device, builds one input device, then services an interrupt-driven vendor interface. Risks/study notes: this is very hardware-near code with global singleton state; incorrect DMI match or quirk selection changes tablet/dock semantics; key state is tracked as a 16-bit mask and reported via both `MSC_SCAN` and key events.
