# Research: sources/bpf-next/drivers/net/ethernet/sfc/mae_counter_format.h

Source group: `group-002641-bc146a1b4646`
Grouped report: `Docs/researches/groups/group-002641-bc146a1b4646_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/mae_counter_format.h`
Constant-only description of EF100 MAE counter-packet version 2 wire format: a 160-bit packetiser header and 128-bit payload, with bit positions, field widths, fixed version/identifier values, and byte-count/packet-count offsets. Its role is parser support for counter RX packets elsewhere, not packet handling itself. Dependencies are none beyond consumers knowing how to extract big bitfields from raw bytes. Risk is entirely consumer-side: because this file provides no helpers, every parser must reproduce offset/width handling correctly.
