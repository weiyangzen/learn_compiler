# Research: sources/bpf-next/drivers/net/ethernet/cavium/liquidio/cn66xx_device.h

Source group: `group-002423-1d8a899681d0`
Grouped report: `Docs/researches/groups/group-002423-1d8a899681d0_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/cn66xx_device.h`
- Purpose: declarations for CN6xxx/CN66xx backend logic.
- Important symbols: `struct octeon_cn6xxx`, PCIe MPS/MRRS enums, and prototypes for reset/setup/interrupt/queue/BAR1/config helpers.
- Dependencies: core LiquidIO queue/register-list types, though declared elsewhere.
- Integration role: establishes the reusable CN6xxx backend API used by both CN66xx and CN68xx sources.
- Risks: many functions are shared across variants, so assumptions in the header are intentionally broad and variant-specific caveats live only in implementation.
- Study notes: the header is effectively the interface contract for the CN6xxx family support layer.
