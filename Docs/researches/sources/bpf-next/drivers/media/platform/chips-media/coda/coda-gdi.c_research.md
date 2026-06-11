# Research: sources/bpf-next/drivers/media/platform/chips-media/coda/coda-gdi.c

Source group: `group-002183-f4a711fc2304`
Grouped report: `Docs/researches/groups/group-002183-f4a711fc2304_research.md`

## `sources/bpf-next/drivers/media/platform/chips-media/coda/coda-gdi.c`
Purpose: programs CODA960 GDI address-mapping registers for linear vs macroblock-raster tiled frame layouts.

Important symbols/configuration:
- Mapping macros: `XY2_*`, `RBC_*`.
- Tables: `xy2ca_zero_map`, `xy2ca_tiled_map`, `rbc2axi_tiled_map`.
- Entry point: `coda_set_gdi_regs()`.

Dependencies:
- Uses `coda.h` for `struct coda_ctx`, device access, and tiled-map enum values.
- Writes CODA9 GDI registers via `coda_write()` and `CODA9_*` macros.

Integration role:
- Called before encode/decode/JPEG runs when CODA960 needs GDI configured to match `ctx->tiled_map_type`.
- Bridges higher-level format/tile decisions from `coda-common.c` and `coda-bit.c`/`coda-jpeg.c` into actual hardware address transform tables.

Risks:
- Purely table-driven hardware programming: small table mistakes can yield silent image corruption rather than clear failures.
- Only two modes are supported here; unsupported/changed hardware mappings would require new tables, not minor logic tweaks.

Study notes:
- The comments explain the meaning of CA/RA/BA address fields better than the code flow.
- Read this alongside `ctx->tiled_map_type` handling in `coda-common.c` and frame-cache setup in `coda-bit.c`.
