# Research: sources/bpf-next/include/linux/rpmsg/ns.h

Source group: `group-003808-17c3880adc80`
Grouped report: `Docs/researches/groups/group-003808-17c3880adc80_research.md`

## `sources/bpf-next/include/linux/rpmsg/ns.h`
Purpose: rpmsg name-service message ABI and registration hook for dynamic channel discovery. Important symbols: packed `struct rpmsg_ns_msg`, `enum rpmsg_ns_flags`, `RPMSG_NS_ADDR`, and `rpmsg_ns_register_device()`.
Dependencies/integration: builds on rpmsg core plus rpmsg byteorder types; received announcements create/destroy rpmsg channel devices. Risks/study notes: struct packing and wrapped-endian fields matter for wire compatibility.
