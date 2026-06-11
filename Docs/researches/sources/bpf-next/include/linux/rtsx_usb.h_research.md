# Research: sources/bpf-next/include/linux/rtsx_usb.h

Source group: `group-003808-17c3880adc80`
Grouped report: `Docs/researches/groups/group-003808-17c3880adc80_research.md`

## `sources/bpf-next/include/linux/rtsx_usb.h`
Purpose: USB variant of the Realtek card-reader interface, with command framing, endpoint protocol, register maps, controller state, and helper APIs. Important symbols: `struct rtsx_ucr`, endpoint/vendor request constants, command-packet field offsets, many register/bit definitions, and APIs like `rtsx_usb_send_cmd`, `rtsx_usb_transfer_data`, `rtsx_usb_switch_clock`, plus inline LED/error-clear helpers.
Dependencies/integration: binds USB bulk/control transfers to similar SD/MS register engines used by the PCI variant. Risks/study notes: command buffer layout is protocol-critical and manually encoded; there is visible duplication with PCI register semantics but not identical numbering or access patterns.
