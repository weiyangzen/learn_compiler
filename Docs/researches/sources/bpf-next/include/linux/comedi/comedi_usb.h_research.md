# Research: sources/bpf-next/include/linux/comedi/comedi_usb.h

Source group: `group-003749-32ab4c95c5e5`
Grouped report: `Docs/researches/groups/group-003749-32ab4c95c5e5_research.md`

## `sources/bpf-next/include/linux/comedi/comedi_usb.h`
- Purpose: USB bus glue for COMEDI drivers.
- Important symbols/configuration: interface/device conversion helpers, auto-config/unconfig, register/unregister helpers, and `module_comedi_usb_driver()`.
- Dependencies: USB core plus COMEDI core.
- Integration role: lets a USB driver hand off probe/remove lifetime to COMEDI core while keeping USB transport specifics in the low-level driver.
- Risks: lifetime coupling between `usb_interface`, `usb_device`, and COMEDI buffers/subdevices is not visible here but is central to safe detach handling.
- Study notes: the simplest of the COMEDI bus wrappers because USB resource setup is mostly handled by the USB core itself.
