# Research: sources/bpf-next/include/linux/serial_bcm63xx.h

Source group: `group-003810-a567e623297f`
Grouped report: `Docs/researches/groups/group-003810-a567e623297f_research.md`

## `sources/bpf-next/include/linux/serial_bcm63xx.h`
- Purpose: register map and bit definitions for Broadcom BCM63xx UART hardware.
- Important symbols/configuration: defines offsets for control/baud/misc/ext-input/interrupt/FIFO registers and detailed masks/shifts for stop bits, parity, FIFO thresholds/fill levels, modem inputs, interrupt status/masks, and FIFO error reporting.
- Dependencies/integration/risk/study notes: this is a pure MMIO register-description header for the BCM63xx serial driver. Risks are bitfield correctness and one apparent oddity: `UART_CTL_TXPAREVEN_SHIFT` and `UART_CTL_TXPAREN_SHIFT` both use shift `18`, which may be intentional hardware encoding or a detail worth verifying in the implementation/spec. Study it as a datasheet transcription.
