# Research: sources/bpf-next/include/uapi/linux/usb/ch9.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/usb/ch9.h`
Core USB device model header and the main USB binary ABI foundation. It defines control request fields, standard request/feature/descriptor constants, packed standard descriptor structs, BOS/device capability structs, endpoint helper inlines, OTG/LPM/PD capability structures, and enums for device speed/state/link state. Dependencies are `<linux/types.h>` and `<asm/byteorder.h>`; integration spans kernel USB subsystems, gadget APIs, usbfs, and userspace protocol code. Risks are broad: strict packed + little-endian semantics, many flexible arrays, spec-version overlays, and helper use that assumes descriptor validity.
