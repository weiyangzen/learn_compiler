# Research: sources/bpf-next/drivers/usb/misc/sisusbvga/sisusb.h

Source group: `group-003443-495f890b0d06`
Grouped report: `Docs/researches/groups/group-003443-495f890b0d06_research.md`

## `sources/bpf-next/drivers/usb/misc/sisusbvga/sisusb.h`
- Purpose: primary public/internal header for the SiS USB VGA driver, defining transport constants, core device structures, and userspace ioctl ABI.
- Important symbols/config: version macros, buffer sizes `SISUSB_IBUF_SIZE`/`SISUSB_OBUF_SIZE`, endpoint numbers, `struct sisusb_usb_data`, `struct sisusb_packet`, `struct sisusb_info`, `struct sisusb_command`, and ioctl numbers `SISUSB_COMMAND`, `SISUSB_GET_CONFIG_SIZE`, `SISUSB_GET_CONFIG`.
- Dependencies: USB core, krefs, wait queues, mutexes, console support via `<linux/vt_kern.h>`, and table/structure types from `sisusb_struct.h`.
- Integration role: centralizes the driver’s internal state layout and its userspace ABI for register access, mode switching, memory clears, and configuration queries.
- Risks: ioctl and struct layouts are part of a stable ABI surface once exposed; the big-endian conversion macro only covers `struct sisusb_packet`, so callers must separately handle endianness rules for video memory and MMIO as documented in comments.
- Study notes: the comments explicitly distinguish three data-path endianness models: I/O/PCI config are CPU-endian, video memory is raw byte-copy, and MMIO must already be byte-swapped by userspace.
