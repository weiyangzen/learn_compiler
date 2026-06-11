# Research: sources/bpf-next/include/uapi/linux/mctp.h

Source group: `group-003874-31d26fbf6517`
Grouped report: `Docs/researches/groups/group-003874-31d26fbf6517_research.md`

## `sources/bpf-next/include/uapi/linux/mctp.h`
- Purpose: socket and ioctl UAPI for Management Component Transport Protocol.
- Important symbols: `mctp_eid_t`, `struct mctp_addr`, `sockaddr_mctp`, `sockaddr_mctp_ext`, `mctp_fq_addr`, network/address constants, tag bits (`MCTP_TAG_*`), socket option `MCTP_OPT_ADDR_EXT`, tag-allocation ioctls and their control structs.
- Dependencies/configuration: depends on socket and netdevice headers for address-family types and `MAX_ADDR_LEN`.
- Integration role: supports MCTP datagram addressing and kernel-managed tag allocation/release, including multi-network-aware `*_TAG2` ioctls.
- Risks: old `mctp_ioc_tag_ctl` is explicitly deprecated because it assumes a default network; multi-network systems should use `mctp_ioc_tag_ctl2`. Tag ownership/preallocation bits must be preserved correctly.
- Study notes: focus on three concepts: routable EIDs plus local network ID, socket addressing, and kernel allocation lifecycle for message tags.
