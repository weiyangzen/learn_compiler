## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`

**Purpose:** Partial generated-style AMD DCN 4.2.0 register field header defining bit shifts and masks for HDA/Audio stream descriptor registers, specifically the tail of `AZSTREAM6_1` and the full visible `AZSTREAM7_1` output stream descriptor block.

**Important symbols/configuration:**
- `AZSTREAM7_1_OUTPUT_STREAM_DESCRIPTOR_CONTROL_AND_STATUS__*`
  - Defines control/status bit fields such as `STREAM_RESET`, `STREAM_RUN`, interrupt enables, `STREAM_NUMBER`, completion/error status, and `FIFO_READY`.
  - Masks indicate single-bit controls plus multi-bit fields:
    - `STRIPE_CONTROL_MASK` = `0x00030000L`
    - `STREAM_NUMBER_MASK` = `0x00F00000L`
- `AZSTREAM7_1_OUTPUT_STREAM_DESCRIPTOR_FORMAT__*`
  - Audio format fields: channel count, bits per sample, sample divisor/multiple/base rate.
- `AZSTREAM7_1_OUTPUT_STREAM_DESCRIPTOR_BDL_POINTER_*`
  - Buffer descriptor list base address fields.
  - Lower address masks split unimplemented low 7 bits from implemented address bits:
    - low unimplemented mask `0x0000007FL`
    - address mask `0xFFFFFF80L`
- `*_LINK_POSITION_IN_CURRENT_BUFFER`, `*_CYCLIC_BUFFER_LENGTH`, `*_LAST_VALID_INDEX`, `*_FIFO_SIZE`
  - Full-width or bounded masks for audio stream position, buffer sizing, descriptor index, and FIFO sizing.

**Dependencies:** This header fragment has no function/code dependencies visible. It provides preprocessor constants consumed by AMD DRM/DCN register access code elsewhere. The `#endif` shows it closes an include guard or conditional opened earlier in the file.

**Integration role:** These macros are ABI/hardware-facing definitions used to compose, mask, extract, or update MMIO register fields for DCN HDA audio stream descriptors. The naming mirrors hardware register blocks and fields, which likely lets driver code use common register helper macros with generated shift/mask names.

**Risks:**
- Any incorrect shift or mask can cause hardware register writes to affect the wrong bits, especially in packed control/status registers.
- Address pointer masks enforce 128-byte alignment via low 7 unimplemented bits; callers must not assume arbitrary lower-address bits are usable.
- Status and control bits share `CONTROL_AND_STATUS`; write paths must avoid unintentionally clearing or setting status bits when manipulating run/reset/interrupt fields.

**Study notes:**
- This is declarative register metadata, not executable logic.
- `AZSTREAM7_1` appears parallel to preceding `AZSTREAM6_1`, suggesting repeated per-stream register definitions.
- The visible block is focused on output stream descriptor programming for AMD display audio, including run control, interrupt behavior, audio format, cyclic buffer configuration, and BDL addressing.
