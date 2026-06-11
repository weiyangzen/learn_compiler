# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_0_0_offset.h

Source group: `group-001470-8b92357cbf74`
Grouped report: `Docs/researches/groups/group-001470-8b92357cbf74_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_0_0_offset.h`

Purpose: this header is a pure register-offset table for the AMD DPCS 3.0.0 display/DP transmit hardware block. It exposes MMIO register names as preprocessor macros and groups them by hardware sub-block and instance.

Important symbols/configuration:
- Include guard: `_dpcs_3_0_0_OFFSET_HEADER`.
- Register-offset macros use the `mm...` naming pattern, for example `mmDPCSTX0_DPCSTX_TX_CLOCK_CNTL`, `mmRDPCSTX0_RDPCSTX_PHY_CNTL0`, `mmDPCSSYS_CR0_DPCSSYS_CR_ADDR`.
- Every register also has a paired `..._BASE_IDX` macro, and every visible one is `2`.
- The file covers six repeated transmitter instances: `DPCSTX0` through `DPCSTX5` and matching `RDPCSTX0` through `RDPCSTX5`.
- Per-instance TX blocks define a compact control set: `TX_CLOCK_CNTL`, `TX_CNTL`, `CBUS_CNTL`, `INTERRUPT_CNTL`, `PLL_UPDATE_ADDR`, `PLL_UPDATE_DATA`, `DEBUG_CONFIG`.
- Per-instance RDPCS blocks define a much larger PHY/control surface: `CNTL`, `CLOCK_CNTL`, interrupt control, CR address/data, SRAM control, scratch/spare, `CNTL2`, `DEBUG_CONFIG`, `PHY_CNTL0`-`PHY_CNTL14`, `PHY_FUSE0`-`PHY_FUSE3`, `PHY_RX_LD_VAL`, and DP-alt-mode-related controls.
- `DPCSSYS_CR{0..4}` aliases reuse the same CR address/data offsets as the corresponding `RDPCS_TX_CR_ADDR/DATA` pair for each instance.

Dependencies:
- This file depends only on the C preprocessor; it contains no code, types, or inline helpers.
- Its practical consumer is MMIO-access code elsewhere in the driver stack that needs exact register addresses.
- Field layouts, masks, and semantic meanings are not present here; this file is offsets only.

Integration role:
- It is part of the ASIC register-description layer under `include/asic_reg`, so it acts as a low-level hardware contract for this IP version.
- The repeated block layout makes it suitable for per-link/per-transmitter programming logic where software selects an instance-specific macro family.
- The `addressBlock` and `base address` comments provide the structural grouping that higher-level driver code or generators can map back to hardware documentation.

Risks:
- Raw macros provide no type safety; mixing `DPCSTX`, `RDPCSTX`, and `DPCSSYS_CR` families is easy.
- Several symbolic names intentionally map to the same numeric offsets (`DPCSSYS_CRx_*` vs. `RDPCS_TX_CR_*`), which can hide aliasing if a caller assumes they are distinct registers.
- The register sets are highly repetitive across instances, so copy/paste mistakes in caller code are a realistic maintenance risk.
- This is version-specific data (`3_0_0`); using it with another IP revision would silently target wrong addresses.

Study notes:
- The main pattern is “same register schema, repeated per transmitter instance.”
- `DPCSTX*` covers top-level TX control, while `RDPCSTX*` expands into PHY, fuse, and DP alt-mode plumbing.
- The visible design suggests instance-oriented programming: first choose link instance, then choose TX/RDPCS/DPCSSYS sub-block, then select the offset macro.
