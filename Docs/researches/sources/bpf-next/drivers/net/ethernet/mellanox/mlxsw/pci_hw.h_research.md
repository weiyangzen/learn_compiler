# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/pci_hw.h

Source group: `group-002578-192f167af754`
Grouped report: `Docs/researches/groups/group-002578-192f167af754_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/pci_hw.h`
- Purpose: hardware layout/spec header for mlxsw PCI register space, queue descriptor formats, CQE/EQE parsing helpers, and constants shared by the PCI transport.
- Important symbols: BAR/register offsets (`MLXSW_PCI_CIR_*`, doorbells, reset readiness), queue geometry constants, WQE field accessors, `enum mlxsw_pci_cqe_v`, and a large set of CQE/EQE accessors generated via `item.h`.
- Dependencies: `item.h` plus Linux bit helpers.
- Integration role: ABI/binary schema for `pci.c`; all descriptor parsing and construction relies on these generated helpers.
- Risks: this file encodes wire/hardware formats directly. Any bad offset/bit definition corrupts DMA descriptors or misparses completion metadata. The CQE-version abstraction hides format differences but makes mixed-version testing important.
- Study notes: CQE v2 adds mirror metadata and timestamp types, with helpers like `mlxsw_pci_cqe2_time_stamp_sec_get()`. `mlxsw_pci_cqe_item_helpers()` is a compact pattern for version-dispatched field access.
