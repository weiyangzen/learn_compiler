# Research: sources/bpf-next/include/uapi/linux/nfc.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/nfc.h`
Purpose: generic-netlink and socket UAPI for NFC devices, targets, LLCP, secure elements, and vendor commands. Important symbols: command/attribute enums, protocol/mode masks, sockaddr structs, size limits, socket option names. Integration role: one shared contract for NFC device management, polling, SE I/O, and NFC sockets. Risks/study notes: many attrs are command-specific, and bitmask protocol IDs are separate from numeric protocol enums.
