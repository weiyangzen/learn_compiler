# Research: sources/bpf-next/drivers/net/ethernet/samsung/sxgbe/sxgbe_mtl.h

Source group: `group-002635-538f91e4b750`
Grouped report: `Docs/researches/groups/group-002635-538f91e4b750_research.md`

## `sources/bpf-next/drivers/net/ethernet/samsung/sxgbe/sxgbe_mtl.h`
Purpose: MTL-facing constants and the `struct sxgbe_mtl_ops` interface contract used by the rest of the SXGBE driver.

- Important symbols/config: ETS/RAA masks, FIFO divisors, RX flow-control threshold enums, TX/RX threshold enums (`ttc_control`, `rtc_control`), and function-pointer table `struct sxgbe_mtl_ops`.
- Dependencies: generic bit macros like `BIT()`, plus consumers in `sxgbe_mtl.c` and `sxgbe_main.c`.
- Integration role: defines the hardware-programming ABI between common driver code and the MTL backend.
- Visible risks: several macros serve as raw masks or pre-shifted values without type/context protection, so callers must clear fields correctly before ORing; the interface exposes enable helpers but not full symmetric disable/reset coverage for every feature.
- Study notes: FIFO sizes are encoded in 256-byte units, and the flow-control threshold enum values are already hardware field encodings, not sizes in bytes.
