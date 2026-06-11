# Research: sources/bpf-next/drivers/greybus/arpc.h

Source group: `group-001850-3d57c64145e0`
Grouped report: `Docs/researches/groups/group-001850-3d57c64145e0_research.md`

## `sources/bpf-next/drivers/greybus/arpc.h`
Packed APBridgeA RPC protocol definitions. It provides result codes, generic request/response headers, request type constants, and specific payload structs for cport connected/quiesce/clear/flush/shutdown operations.

Integration role is binary ABI definition for Greybus-adjacent RPC traffic. Main risks are packed layout and endianness correctness: callers must serialize little-endian fields exactly and respect the header size semantics.
