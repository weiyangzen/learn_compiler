# Research: sources/bpf-next/drivers/firewire/packet-header-definitions.h

Source group: `group-001287-e7736d8ae2f3`
Grouped report: `Docs/researches/groups/group-001287-e7736d8ae2f3_research.md`

## `sources/bpf-next/drivers/firewire/packet-header-definitions.h`
- Purpose: inline serializers/deserializers for IEEE1394 asynchronous packet headers and isochronous packet headers in their wire-format bit layout.
- Important symbols/config: async accessors for destination/source/tlabel/retry/tcode/rcode/offset/data length/extended tcode across `ASYNC_HEADER_QUADLET_COUNT`, plus isochronous accessors for data length/tag/channel/tcode/sy.
- Dependencies: only `linux/types.h`; this header operates on host-endian `u32` header quadlets, not DMA-specific `__le32` layouts.
- Integration role: used by `ohci.c` to interpret FireWire packet headers after DMA deserialization and by KUnit tests in `packet-serdes-test.c`.
- Risks/study notes: `ASYNC_HEADER_Q1_RCODE_SHIFT/MASK` are defined twice identically, which is harmless but noisy; like the OHCI helpers, these setters do no bounds checking and assume callers supply spec-valid field values.
