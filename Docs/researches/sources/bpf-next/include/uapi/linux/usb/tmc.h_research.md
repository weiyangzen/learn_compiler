# Research: sources/bpf-next/include/uapi/linux/usb/tmc.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/usb/tmc.h`
USB Test and Measurement Class + USB488 userspace ioctl header. It defines USBTMC status/request constants, packed request/message structs (`usbtmc_request`, `usbtmc_ctrlrequest`, `usbtmc_termchar`, `usbtmc_message`), many ioctl commands, and USB488 capability bits. It depends on `<linux/types.h>` and integrates with the `usbtmc` driver for direct instrument control. Risks: many async/sync mode semantics are encoded only in comments/flags, pointer-bearing structs are userspace-sensitive, and capability bits have overlapping numeric values by spec design.
