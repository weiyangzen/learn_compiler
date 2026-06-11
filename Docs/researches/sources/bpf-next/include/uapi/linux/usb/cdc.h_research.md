# Research: sources/bpf-next/include/uapi/linux/usb/cdc.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/usb/cdc.h`
Broad USB CDC class header spanning ACM, Ethernet, NCM, MBIM, and related descriptor/request definitions. It includes class/protocol IDs, many packed descriptor structs, request/notification constants, line coding, packet filter bits, and NCM transfer structures (`nth`, `ndp`, `dpe`, NTB parameters/input-size). Integration is with USB communication device parsers/drivers in host and gadget roles. Risks are significant around packed variable-length descriptors, flexible arrays via `__DECLARE_FLEX_ARRAY`, endianness handling, and multiple spec families sharing one namespace.
