# Research: sources/bpf-next/include/uapi/linux/socket.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/socket.h`
- Purpose: common socket ABI primitives shared across networking UAPIs.
- Important symbols/config: `__kernel_sa_family_t`, fixed-size/aligned `__kernel_sockaddr_storage`, socket buffer lock flags, and TX rehash policy constants.
- Dependencies/integration: many other headers embed this storage/family type.
- Risks: `__kernel_sockaddr_storage` uses anonymous union/struct for alignment control; consumers relying on exact layout should treat `_K_SS_MAXSIZE` as ABI.
- Study notes: intentionally minimal common substrate, distinct from libc `sys/socket.h` convenience APIs.
