# Research: sources/bpf-next/include/uapi/linux/firewire-constants.h

Source group: `group-003870-ac153c2a5a65`
Grouped report: `Docs/researches/groups/group-003870-ac153c2a5a65_research.md`

## `sources/bpf-next/include/uapi/linux/firewire-constants.h`
- Purpose: shared IEEE 1394 transaction, response, speed, ack, and retry constants.
- Important symbols: `TCODE_*`, `EXTCODE_*`, Linux-specific lock tcodes, `RCODE_*` and Linux-specific error rcodes, `SCODE_*`, `ACK_*`, and `RETRY_*`.
- Dependencies/integration/risk: standalone constants header used by the FireWire cdev ABI and likely kernel/userspace protocol code. The Linux-specific tcode/rcode extensions are important because they go beyond raw IEEE values.
