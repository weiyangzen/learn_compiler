# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_0_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_0_0_sh_mask.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_0_0_sh_mask.h/chunk-88a2a99c1bab-00001-of-00002_research.md` |
| 2 | 262144-430998 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_0_0_sh_mask.h/chunk-88a2a99c1bab-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-88a2a99c1bab-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_0_0_sh_mask.h`

This is an AMD GPU DRM hardware register bitfield header for DPCS 2.0.0. The visible chunk contains only preprocessor constants: per-register field shift values and masks used by driver code to compose, extract, and test MMIO register values. It is guarded by `_dpcs_2_0_0_SH_MASK_HEADER` and carries the AMD permissive license header.

Important symbol families are organized by generated `addressBlock` comments. The visible blocks cover `DPCSTX0` through `DPCSTX3`, their corresponding `RDPCSTX0` through `RDPCSTX3`, and `DPCSSYS_CR0` through `DPCSSYS_CR2`. Each register field has paired macros like `...__FIELD__SHIFT` and `...__FIELD_MASK`. Major functional groups include TX clock control, TX FIFO and soft reset control, CBUS control, interrupt/error status and masks, PLL update address/data, debug configuration, CR address/data access, SRAM and memory power control, DPALT access/control, and PHY control/fuse registers.

The DPCSTX blocks are comparatively small and repeated per transmitter. They define symbol clock gating/enabling bits, TX PLL update request/pending bits, data swap/order inversion, FIFO enable/start/read delay, CBUS write delay/reset, interrupt clear/error/mask bits, PLL update data/address fields, and debug clock selection controls.

The RDPCSTX blocks are larger and expose retimer/PHY-facing control. Visible fields include lane FIFO enables, register-block enables, DPALT status, external refclk and SRAM clock control, DPALT toggle interrupts, TX CR address/data windows, memory power state/fuse fields, DMCU DPALT block controls, debug selectors, PHY reset/power state, HDMI mode enable, ref range, boost level, RTUNE request/ack, reference clock detect, SRAM init/load status, per-lane DP TX reset/disable/clock/data/request/ack bits, loopback bits, termination/inversion/equalization/protection controls, per-lane rate/width/detect fields, MPLLB fractional/SSC/multiplier/divider controls, PHY fuse/equalization fields, and DPALT reserved mirror/control registers.

Dependencies are implicit rather than direct: this header defines constants consumed by AMD display/DRM C code elsewhere, likely alongside matching register-address headers. It has no includes, functions, structs, or generated helper macros in the visible chunk. Its integration role is ABI- and hardware-contract relevant: these constants encode exact bit positions for ASIC registers, so higher-level driver logic depends on them being numerically correct.

Risks are mostly generated-header risks. A wrong mask or shift can silently program the wrong hardware bit, especially in dense PHY and PLL registers. Repeated TX/RDPCSTX blocks are prone to copy-generation mistakes; the visible repeated patterns are intentional, but reviewers should verify against the authoritative register spec rather than “deduplicating” them. Several fields have names ending in `_MASK_MASK`, which looks odd but follows the generator convention for hardware fields named `..._MASK`; code should treat these as legitimate macro names. This chunk ends mid-definition at `RDPCSTX3_RDPCSTX_PHY_CNTL11__RDPCS_PHY_DP_MPLLB_MULTIPLIER_MASK`, so the file is incomplete here and later registers/footer cannot be assessed.

Study notes: read this file as a register schema, not executable logic. Group macros by prefix (`DPCSTXn`, `RDPCSTXn`, `DPCSSYS_CRn`) and by register comment. For any code using these constants, check whether it pairs masks with shifts consistently and preserves unrelated bits during read-modify-write operations. Fields ending in `_CLR`, `_REQ`, `_ACK`, `_CLOCK_ON`, `_STABLE`, or `_RESULT` likely represent hardware handshakes/status semantics, but the exact behavior is not defined in this header.

### Chunk 2: `chunk-88a2a99c1bab-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_0_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for DPCS 2.0.0 display PHY/control blocks. It defines `_SHIFT` and `_MASK` macros used by driver code to pack, extract, and update hardware register fields without hard-coded bit arithmetic at call sites. The visible portion covers later DPCSTX/RDPCSTX instances, DPCSRX receive controls, DPALT access controls, PHY controls, PLL/MPLL programming, SRAM/memory power controls, fuse fields, debug controls, interrupt/status fields, and CR address/data windows.

Important symbol families are organized by address block comments. `DPCSRX_*` macros describe receive-side PHY reset, RX clock gating/enables, RX lane enables, FIFO controls, CBUS timing/reset, register/RX FIFO error status, index-mode address/data, and debug muxing. `DPCSTX4_*` and `DPCSTX5_*` describe transmit-side clock control, TX FIFO/PLL update control, CBUS reset/delay, interrupt bits, PLL update address/data windows, and debug configuration. `RDPCSTX4_*` and `RDPCSTX5_*` mirror richer reduced/display TX control: resets, SRAM reset, per-lane FIFO enable, DPALT block status, clock enables, interrupt/toggle handling, CR address/data, memory power/fuse controls, scratch, debug counters, and extensive PHY lane/PLL fields.

The PHY-related macros are the densest and most hardware-sensitive. `RDPCSTX{4,5}_RDPCSTX_PHY_CNTL0` covers global PHY reset, TCA/APB reset, HDMI mode, reference range, VBOOST, reference clock detect, SRAM status, and bypass. `PHY_CNTL1` covers power-gating and PCS/PMA/analog power stable signals. `PHY_CNTL3` and `PHY_CNTL6` repeat a per-lane layout for four DP TX lanes: reset/disable/clock-ready/data-enable/request/ack, pstate, MPLL enable, DPALT 4-lane/disable ack, and DP reference clock control. `PHY_CNTL7` through `PHY_CNTL14` define MPLLB fractional-N, SSC, multiplier, divider, force, calibration, and HDMI/DP clock divisor fields. Fuse registers expose lane equalization defaults and PLL/DCO trim values.

Dependencies are purely preprocessor-level: this header provides constants and depends on consumers to include the matching register-address header and use AMD register helper macros correctly. There are no functions, types, or runtime logic in this chunk. The macros encode 32-bit register layouts using hexadecimal shifts and masks with `L` suffixes, so integration depends on exact consistency between `_SHIFT`, `_MASK`, register address definitions, and the ASIC documentation/source generator.

Integration role is low-level ABI-like hardware definition. Driver code can compose values such as `(value << FIELD__SHIFT) & FIELD_MASK`, poll status bits like `*_CLOCK_ON_MASK`, clear interrupt/error bits like `*_ERROR_CLR_MASK`, or program PLL/divider fields. Because these constants describe MMIO-visible hardware layout, changes can affect display bring-up, link training, DP/HDMI clocking, DPALT behavior, power management, and debug access.

Risks are mostly silent correctness risks. A wrong mask/shift pair can write adjacent reserved or control bits, especially in packed lane registers where lanes occupy repeated byte/nibble regions. Several names contain `MASK_MASK` because the field itself is named `*_MASK`; this is awkward but intentional-looking and can confuse search or code generation. `RESERVED` DPALT/DMCU fields are still given masks and shifts, so consumers should avoid writing them unless the associated hardware flow explicitly requires it. The chunk starts mid-file with a dangling `0L`, so this is only a partial view and the leading context/header guard/opening macros are unavailable here.

Study notes: treat this file as generated register metadata, not hand-authored driver logic. Learn the naming grammar first: `<block>_<register>__<field>__SHIFT` and `<block>_<register>__<field>_MASK`. Compare repeated `RDPCSTX4` and `RDPCSTX5` groups to understand instance replication. For driver usage, focus on reset sequencing, clock enable/status polling, FIFO start delays, PLL update request/pending fields, interrupt clear/mask fields, and DPALT driver-access controls, since those are the fields most likely to appear in real control paths.
