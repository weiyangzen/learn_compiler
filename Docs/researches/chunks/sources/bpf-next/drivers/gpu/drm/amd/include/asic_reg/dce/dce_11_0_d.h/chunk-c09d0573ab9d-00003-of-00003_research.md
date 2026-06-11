## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_d.h`

- Purpose: this chunk is a register-address catalog for DCE 11.0 display hardware. It contains only `#define` constants mapping symbolic register names to MMIO or indexed-register offsets; there is no control flow, data structure, or runtime logic here.

- Important symbol families:
  - Legacy VGA/CRT block: `ixCRT*`, `ixGRA*`, `ixATTR*`, `mmVGA_*`, `mmD1VGA_CONTROL`..`mmD6VGA_CONTROL`.
  - PHY/clocking: `mmPLL_*`, `mmBPHYC_PLL{0,1,2}_*`, `mmVGA*_PPLL_*`, `mmDISPPLL_BG_CNTL`.
  - UNIPHY transmitter/PLL lanes: `mmUNIPHY_*` plus per-instance aliases `mmBPHYC_UNIPHY{0..8}_*`.
  - Display pipe arbitration/power: `mmDPG_*`, `mmDMIF_PG{0..5}_*`, `mmDPGV*_*`.
  - HDMI/DP audio codec and controller space: large `mmAZALIA_*`, `ixAZALIA_*`, stream/endpoint index-data pairs, CRC/debug registers.
  - Blending/front-end/display timing blocks: `mmBLND*_*`, `mmDCFE*_*`, `mmCRTCV_*`, `mmWB_*`, `mmCNV_*`.
  - Hotplug / interrupt / I2C support: `mmDC_HPD_*`, `mmDISP_INTERRUPT_STATUS*`, `mmDC_I2C_*`, `mmGENERIC_I2C_*`.
  - XDMA transport: `mmXDMA_*`, including master/slave pipe/channel register banks.

- Configuration patterns worth noting:
  - Repeated aliasing is pervasive: a generic name and many per-instance names share the same semantic register class but differ by base offset, e.g. `mmUNIPHY_*` vs `mmBPHYC_UNIPHYn_*`, `mmBLND*`, `mmDCFE*`, `mmXDMA_MSTR_PIPE*`, `mmXDMA_SLV_CHANNEL*`.
  - Some addresses are intentionally shared by multiple symbolic names for indexed/data-port usage, e.g. `mmGRPH8_IDX` and `mmGRPH8_DATA` both `0xf3`, `mmATTRX/mmATTRDW/mmATTRDR` all `0xf0`, `mmIMMEDIATE_COMMAND_OUTPUT_INTERFACE*` aliases.
  - `mm*` names denote direct register offsets; `ix*` names denote index values written through an index/data aperture.

- Dependencies and integration role:
  - The file depends only on the C preprocessor in the visible chunk.
  - Its integration role is ABI-like: driver code elsewhere can use these constants to perform exact register reads/writes against DCE 11.0 hardware blocks without hardcoding raw numbers.

- Risks:
  - This file has no validation layer; a wrong constant or wrong register family selection becomes silent hardware misprogramming.
  - Alias-heavy naming increases the chance of confusing indexed-register selectors with MMIO offsets, or generic names with per-instance ones.
  - Large repeated banks (`UNIPHY`, `AZALIA`, `XDMA`, `BLND`, `DCFE`) make off-by-one-instance mistakes easy during manual maintenance or review.
  - Because this is effectively hardware ABI, even cosmetic-looking edits can break bring-up, power management, display timing, or audio routing.

- Study notes:
  - Read this as a hardware map, not as logic.
  - Group symbols by subsystem first, then by replication pattern (`0..5`, `0..8`, pipe/channel/endpoint suffixes).
  - Pay attention to index/data pairs and same-address aliases; those encode access method, not duplicate functionality.
  - For later research, the most behaviorally important clusters in this chunk are PLL/UNIPHY clocking, AZALIA audio endpoint programming, DPG/DMIF arbitration, DCFE/BLND/CRTCV timing pipeline, and XDMA transport.
