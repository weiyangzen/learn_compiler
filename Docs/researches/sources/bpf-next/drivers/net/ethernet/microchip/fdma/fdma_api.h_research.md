# Research: sources/bpf-next/drivers/net/ethernet/microchip/fdma/fdma_api.h

Source group: `group-002589-3bb7bf3e4667`
Grouped report: `Docs/researches/groups/group-002589-3bb7bf3e4667_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/fdma/fdma_api.h`
- Purpose: Public API and data model for the Microchip FDMA helper layer.
- Important symbols/config: `struct fdma_db`, `struct fdma_dcb`, `struct fdma_ops`, and `struct fdma` define the abstraction; bitfield macros like `FDMA_DCB_INFO_*` and `FDMA_DCB_STATUS_*` encode hardware descriptor words; inline helpers cover ring navigation, completion checks, length extraction, nextptr/dataptr address derivation, and “contiguous XDP-capable layout” address formulas.
- Dependencies: Linux DMA/types headers and `XDP_PACKET_HEADROOM` from networking headers. Function declarations match the implementations in `fdma_api.c`.
- Integration role: This is the ABI-like contract consumers program against. It standardizes descriptor structure shape and the minimal operations required for multiple switchcore drivers to share setup logic.
- Risks: `FDMA_DB_MAX` is fixed at 15 and baked into `struct fdma_dcb`; callers must ensure `n_dbs` never exceeds that. `fdma_dcb_is_reusable()` relies on `db_index != n_dbs`, so callers must manage `db_index` carefully. The contiguous dataptr helpers assume DCBs and buffers share one contiguous allocation and that XDP headroom is desired.
- Study notes: The header comment diagram is central. Treat the inline helpers as the normal control surface and the exported functions as bulk initialization/allocation helpers.
