# Research: sources/bpf-next/drivers/soc/mediatek/mtk-mmsys.h

Source group: `group-003289-147066e38e74`
Grouped report: `Docs/researches/groups/group-003289-147066e38e74_research.md`

## `sources/bpf-next/drivers/soc/mediatek/mtk-mmsys.h`
Purpose: shared MMSYS register/mask definitions, route descriptor types, driver-data structure, and default route table.

Important symbols/config:
- Core register/mask constants for older/default MMSYS layouts.
- `MMSYS_RST_NR(bank, bit)` packs banked reset numbers into a flat index.
- `MMSYS_ROUTE(...)` macro builds a `struct mtk_mmsys_routes` entry and enforces compile-time mask/selection validity with `__BUILD_BUG_ON_ZERO_MSG`.
- `struct mtk_mmsys_driver_data` describes per-SoC runtime behavior.

Dependencies/integration:
- Included by `mtk-mmsys.c` and SoC-specific headers.
- `mmsys_default_routing_table[]` is shared by MT2701 and MT2712 in the main driver.

Risks/study notes:
- The compile-time validation in `MMSYS_ROUTE` is a key safety feature: broken mask/value combinations fail the build rather than misprogram hardware.
- The default table is explicitly incomplete/approximate per the comment; only verified routes should be assumed valid.
