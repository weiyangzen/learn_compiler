# Research: sources/bpf-next/drivers/net/ethernet/cavium/liquidio/cn23xx_pf_device.h

Source group: `group-002423-1d8a899681d0`
Grouped report: `Docs/researches/groups/group-002423-1d8a899681d0_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/cn23xx_pf_device.h`
- Purpose: PF-facing declarations for CN23xx LiquidIO support.
- Important symbols: `struct octeon_cn23xx_pf` with interrupt register pointers/mask/config, `struct oct_vf_stats`, and exported setup/helper prototypes.
- Dependencies: `cn23xx_pf_regs.h` plus core LiquidIO types declared elsewhere.
- Integration role: defines the chip-private state stored in `oct->chip` and the outward API used by the rest of LiquidIO.
- Risks: header exposes several helpers tied to mailbox/SR-IOV assumptions; `cn23xx_get_vf_stats()` parameter name `ifidx` in prototype mismatches `vfidx` in implementation, harmless but noisy for readers.
- Study notes: use this as the small index before diving into the larger `.c` and register header.
