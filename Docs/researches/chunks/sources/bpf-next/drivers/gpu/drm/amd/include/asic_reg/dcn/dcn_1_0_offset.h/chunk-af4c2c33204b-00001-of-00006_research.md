## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h`

**Purpose:** Partial generated register-offset header for AMD DCN 1.0 display hardware. It exports `#define` constants mapping logical register names to MMIO word offsets plus a paired `*_BASE_IDX`, grouped by hardware address block. There is no executable logic here; the file is part of the register-description layer that other driver code uses to program display, audio, hub, power, and timing hardware.

**Important symbols / configuration visible in this chunk:**
- Include guard: `_dcn_1_0_OFFSET_HEADER`.
- Naming pattern: almost every register has `mm<NAME>` and `mm<NAME>_BASE_IDX`.
  - Example: `mmCORB_WRITE_POINTER 0x0000`, `mmCORB_WRITE_POINTER_BASE_IDX 0`.
  - `BASE_IDX` varies by block (`0`, `1`, `2`) and appears to identify the register aperture/indexing domain used by callers.
- The file is organized by commented `addressBlock` and `base address` sections, which are the real structure of the header.
- Major visible register families:
  - **HDA / Azalia audio**: `mmCORB_*`, `mmRIRB_*`, `mmAZSTREAM[0-7]_...`, `mmAZALIA_*`, `mmAZF0STREAM*`, `mmAZF0ENDPOINT*`, `mmAZF0INPUTENDPOINT*`, root codec registers like `mmAZALIA_F0_CODEC_*`.
  - **Legacy VGA / VGAIF**: `mmVGA_*`, `mmD[1-6]VGA_CONTROL`, `mmMCIF_*`, plus legacy indexed aliases like `mmCRTC8_IDX`, `mmSEQ8_DATA`, `mmDAC_*`.
  - **DCCG / clocks / DTOs**: `mmPHYPLL*`, `mmDP_DTO*`, `mmDCCG_AUDIO_DTO*`, `mmDISPCLK_*`, `mmDCFCLK_CNTL`, `mmAVSYNC_COUNTER_*`.
  - **Perf counters**: repeated `mmDC_PERFMON[0-8]_*` blocks for different IPs.
  - **DMU / DMCU / power gating**: `mmDOMAIN*_PG_*`, `mmDMCU_*`, `mmDMU_*`, interrupt/status blocks.
  - **Writeback / scaler / MCIF WB**: `mmCNV[0-1]_*`, `mmWBSCL[0-1]_*`, `mmMCIF_WB[0-1]_*`.
  - **DCHUBBUB / HUBP / HUBPREQ / HUBPRET / cursor**: arbitration/watermark registers, VM aperture/page-table registers, surface address/flip registers, cursor registers.

**Dependencies and integration role:**
- This header is self-contained in the chunk shown: only comments, the include guard, and macro definitions.
- Its consumers are driver code paths that need stable symbolic names for register programming; the block comments and offset tables are the ABI between hardware documentation/generation tooling and low-level MMIO code.
- Register duplication is intentional in places: multiple symbolic names share the same offset because a single indexed port is reused for different logical views (`mmCRTC8_IDX` and `mmCRTC8_DATA`, `mmATTRDW/mmATTRX/mmATTRDR`, etc.).

**Risks / maintenance concerns:**
- High risk of silent hardware breakage if any offset or `BASE_IDX` is wrong; there is no type safety or runtime validation in this layer.
- Alias-heavy regions can be confusing: same numeric offset can represent different access semantics depending on programming sequence.
- Repetitive per-instance blocks (`AZSTREAM0..7`, `HUBP0..1`, `MCIF_WB0..1`) invite copy/paste or generation drift issues.
- This chunk is truncated mid-definition (`mmHUBPREQ1_DST_AFTER_SCALER` area), so any review must treat it as incomplete.

**Study notes:**
- Read this file by hardware block, not linearly. The `addressBlock` comments are the useful map.
- Separate “transport” registers from “content” registers:
  - transport/control: clocking, power, interrupt, DMA, arbitration, VM/aperture;
  - content/pipeline: surface addresses, viewport dimensions, scaler coefficients, cursor, writeback conversion.
- The most reusable pattern in this chunk is: instance-prefixed register families with identical layouts shifted by base address.
- For downstream code reading, focus first on:
  - HDA/Azalia stream and controller registers if studying display-audio,
  - `DCCG_*`/`PHYPLL*`/`DTO*` if studying clock generation,
  - `DCHUBBUB_*` and `HUBPREQ*` if studying memory request scheduling and VM/surface programming.
