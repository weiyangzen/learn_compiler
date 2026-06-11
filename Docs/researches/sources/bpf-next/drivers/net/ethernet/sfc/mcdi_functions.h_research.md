# Research: sources/bpf-next/drivers/net/ethernet/sfc/mcdi_functions.h

Source group: `group-002642-0ac9d5351d29`
Grouped report: `Docs/researches/groups/group-002642-0ac9d5351d29_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/mcdi_functions.h`
- Purpose: exported prototypes for MCDI-backed queue/resource operations.
- Important symbols/config:
  - Declares VI allocation/free, EVQ/TXQ/RXQ lifecycle, DMAQ finalization, VI window stride mapping, and PF index query.
- Dependencies:
  - Pure interface header for implementations in `mcdi_functions.c`.
- Integration role:
  - Lets other driver units use the MCDI queue/resource helpers without exposing implementation details.
- Risks:
  - No inline validation here; correctness is entirely delegated to callers and the `.c` implementation.
- Study notes:
  - Read alongside `mcdi_functions.c`; the header itself is straightforward.
