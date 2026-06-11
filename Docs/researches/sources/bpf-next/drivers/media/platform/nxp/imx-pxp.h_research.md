# Research: sources/bpf-next/drivers/media/platform/nxp/imx-pxp.h

Source group: `group-002193-b775997225d0`
Grouped report: `Docs/researches/groups/group-002193-b775997225d0_research.md`

## `sources/bpf-next/drivers/media/platform/nxp/imx-pxp.h`

- Purpose: register map and bitfield definitions for the Freescale/NXP PXP block used by the driver.
- Important symbols: `HW_PXP_*` register offsets, `BM_/BF_/BV_` mask/field/value macros, CSC register fields, data-path mux selectors, IRQ masks/status bits, and version extraction fields.
- Dependencies: consumed directly by `imx-pxp.c`; designed for 32-bit MMIO/register access and bit composition.
- Integration role: acts as the hardware ABI for the driver, including DMA buffer address registers, scaling/crop registers, CSC coefficient packing, and data-path routing controls.
- Risks: macros are purely textual and assume side-effect-free arguments; many reserved fields are exposed but not guarded; address registers are 32-bit, so any wider DMA-address support would need separate handling not visible here.
- Study notes: the `BF_PXP_CSC1_COEF0_UV_OFFSET()` multiply-based definition explicitly documents a compiler workaround; version decoding in the C file uses `FIELD_GET()` over `BM_PXP_VERSION_*`, while most other fields use the older `BF_*` macro style.
