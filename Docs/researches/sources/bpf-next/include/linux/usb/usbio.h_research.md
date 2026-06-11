# Research: sources/bpf-next/include/linux/usb/usbio.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/usb/usbio.h`
Purpose: shared protocol/API for Intel USBIO auxiliary-bus devices exposing GPIO/I2C over USB. Important symbols: client names, quirk bits, packet header/control/bulk packet layouts, GPIO/I2C command enums and request structs, transport helpers (`usbio_control_msg`, `usbio_bulk_msg`, acquire/release, ACPI bind). Dependencies: auxiliary bus, ACPI IDs, endian/types/list helpers. Integration role: common header between USBIO core and its child function drivers. Risks: packed variable-length structs use `__counted_by`, so size fields are ABI-critical; quirk bits materially alter wire protocol behavior; speed/capability fields are device-defined and must be interpreted carefully. Study notes: bulk and control packet formats differ in length width (`u8` vs `__le16`), and chunked I2C transfer quirks indicate fragmented transport support.
