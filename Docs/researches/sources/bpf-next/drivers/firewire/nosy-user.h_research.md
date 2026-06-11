# Research: sources/bpf-next/drivers/firewire/nosy-user.h

Source group: `group-001287-e7736d8ae2f3`
Grouped report: `Docs/researches/groups/group-001287-e7736d8ae2f3_research.md`

## `sources/bpf-next/drivers/firewire/nosy-user.h`
- Purpose: user-visible ABI for the `nosy` snoop driver.
- Important symbols/config: IOCTLs are `NOSY_IOC_GET_STATS`, `NOSY_IOC_START`, `NOSY_IOC_STOP`, and `NOSY_IOC_FILTER`; `struct nosy_stats` reports total and lost packet counts.
- Dependencies: only UAPI-style kernel headers `linux/ioctl.h` and `linux/types.h`.
- Integration role: this header defines how userspace controls capture start/stop/filtering and interprets the packet stream returned by the misc char device implemented in `nosy.c`.
- Risks/study notes: packet layout is part of the ABI and explicitly mixes CPU-endian timestamp quadlets with little-endian packet/ack quadlets; any userspace parser must honor that exact format.
