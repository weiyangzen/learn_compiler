# Chunk Research: chunk_84bffc49f8f5_0028

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 67233-67286

## Scope

This chunk is the final slice of the generated DCN 4.2.0 shift/mask header. It covers the tail of the `AZSTREAM7_1_OUTPUT_STREAM_DESCRIPTOR_CONTROL_AND_STATUS` bitfield definitions, the remaining `AZSTREAM7_1_OUTPUT_STREAM_DESCRIPTOR_*` HDA/Azalia output stream descriptor field definitions, and the closing `#endif` for the header include guard.

The range is data-only C preprocessor content. It defines symbolic bit shifts and masks for hardware MMIO register fields; it contains no functions, structs, enums, inline helpers, or executable statements.

## APIs And Data Defined

- The exported API is a set of `#define` macros named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- For `AZSTREAM7_1_OUTPUT_STREAM_DESCRIPTOR_CONTROL_AND_STATUS`, this chunk defines visible shifts for `TRAFFIC_PRIORITY`, `STREAM_NUMBER`, `BUFFER_COMPLETION_INTERRUPT_STATUS`, `FIFO_ERROR`, `DESCRIPTOR_ERROR`, and `FIFO_READY`, then masks for the full visible control/status field set:
  - low control bits: `STREAM_RESET`, `STREAM_RUN`, `INTERRUPT_ON_COMPLETION_ENABLE`, `FIFO_ERROR_INTERRUPT_ENABLE`, and `DESCRIPTOR_ERROR_INTERRUPT_ENABLE`;
  - scheduling/identity fields: `STRIPE_CONTROL`, `TRAFFIC_PRIORITY`, and `STREAM_NUMBER`;
  - status/error bits: `BUFFER_COMPLETION_INTERRUPT_STATUS`, `FIFO_ERROR`, `DESCRIPTOR_ERROR`, and `FIFO_READY`.
- Full-width descriptor value registers are represented with shift `0x0` and mask `0xFFFFFFFFL`: `LINK_POSITION_IN_CURRENT_BUFFER`, `CYCLIC_BUFFER_LENGTH`, `BDL_POINTER_UPPER_BASE_ADDRESS`, and `LINK_POSITION_IN_CURRENT_BUFFER_ALIAS`.
- `LAST_VALID_INDEX` is an 8-bit field at shift `0x0` with mask `0x000000FFL`.
- `FIFO_SIZE` is a 16-bit field at shift `0x0` with mask `0xFFFFL`.
- `AZSTREAM7_1_OUTPUT_STREAM_DESCRIPTOR_FORMAT` defines HDA stream format fields: `NUMBER_OF_CHANNELS`, `BITS_PER_SAMPLE`, `SAMPLE_BASE_DIVISOR`, `SAMPLE_BASE_MULTIPLE`, and `SAMPLE_BASE_RATE`.
- `AZSTREAM7_1_OUTPUT_STREAM_DESCRIPTOR_BDL_POINTER_LOWER_BASE_ADDRESS` splits the lower buffer descriptor list pointer into unimplemented low bits `0x0000007FL` and the implemented address bits `0xFFFFFF80L`, implying 128-byte alignment for the lower address field.

These field macros pair with register offset macros in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`, where the matching `regAZSTREAM7_1_OUTPUT_STREAM_DESCRIPTOR_*` registers are defined around offsets `0x4b7058` through `0x4b705f`, with the link-position alias at `0x4b7859`.

## Control Flow

There is no direct runtime control flow in this chunk. The macros participate in control flow indirectly through register access helpers and token-pasting macros used elsewhere in AMD display code.

The typical consuming flow is:

1. A DCN 4.2.0 implementation file includes `dcn_4_2_0_sh_mask.h` and the matching offset header.
2. Register table macros bind a symbolic `regAZSTREAM7_1_OUTPUT_STREAM_DESCRIPTOR_*` offset to its corresponding field masks and shifts.
3. MMIO read/write/update helpers use the shift and mask constants to isolate, compose, or test individual HDA output stream descriptor fields.
4. Hardware state changes when those helpers program stream run/reset, interrupt enables, audio format, cyclic buffer length, last valid BDL index, or BDL pointer registers.

Because this is the final header slice, line 67286 only closes the include guard opened earlier in the file. It does not close a local block introduced inside this chunk.

## State And Data Effects

- The chunk itself has no mutable software state and performs no reads or writes.
- Its constants describe hardware register state for the AZSTREAM7_1 output stream descriptor in the DCN 4.2.0 HDA/Azalia audio block.
- Consumer writes to `CONTROL_AND_STATUS` can reset or run the stream, enable completion/error interrupts, set stripe/priority/stream-number fields, or acknowledge/status-check completion and error bits depending on register semantics outside this chunk.
- Consumer reads from `LINK_POSITION_IN_CURRENT_BUFFER` or its alias observe the current DMA link position within the active cyclic buffer.
- Consumer writes to `CYCLIC_BUFFER_LENGTH`, `LAST_VALID_INDEX`, `FORMAT`, and BDL pointer registers configure the stream buffer layout and audio sample format.
- The lower BDL pointer field layout reserves/unimplements bits 0-6 and places the usable lower base address at bit 7, so callers must preserve alignment and avoid treating the field as an arbitrary 32-bit byte address.

## Dependencies

- Matching register addresses are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`.
- This header is included by DCN 4.2 display implementation files such as `dmub/src/dmub_dcn42.c`, `dc/irq/dcn42/irq_service_dcn42.c`, `dc/clk_mgr/dcn42/dcn42_clk_mgr.c`, `dc/gpio/dcn42/hw_translate_dcn42.c`, `dc/gpio/dcn42/hw_factory_dcn42.c`, and `dc/resource/dcn42/dcn42_resource.c`.
- Register access depends on AMD display infrastructure that combines generated offset, base-index, mask, and shift macros into MMIO operations.
- The same AZSTREAM7_1 field layout appears in other generated DCN shift/mask headers, including older variants such as `dcn_1_0_sh_mask.h` and `dcn_3_1_6_sh_mask.h`; this suggests a stable HDA stream descriptor contract, but DCN 4.2.0 consumers must still use the DCN 4.2.0 offset map.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A single wrong mask or shift can make a register update alter the wrong hardware bit while still compiling cleanly.
- The chunk starts mid-definition for `AZSTREAM7_1_OUTPUT_STREAM_DESCRIPTOR_CONTROL_AND_STATUS`; the `STREAM_RESET`, `STREAM_RUN`, interrupt-enable, and `STRIPE_CONTROL` shift macros are just before the requested range. Any field completeness check must account for that previous slice.
- The `FORMAT` masks are narrow and adjacent. Incorrect shifting or failure to mask input values can corrupt neighboring audio format fields.
- `BDL_POINTER_LOWER_BASE_ADDRESS` must keep the low unimplemented bits separate from the implemented address field. Treating the full 32-bit value as writable address data risks misaligned or invalid BDL programming.
- `FIFO_SIZE` and `FORMAT` share the same offset in the matching offset header, so consumers must respect register semantics and access width/aliasing rules from the hardware specification.
- The `L` suffix on mask constants preserves the generated macro form. Mechanical rewrites that change literal types could affect warning behavior or macro arithmetic in consumers.
- The final `#endif` is part of the whole header's syntactic correctness. Removing or duplicating it would break all users of `dcn_4_2_0_sh_mask.h`.

## Unresolved Cross-Chunk References

- Lines before 67233 contain the beginning of `AZSTREAM7_1_OUTPUT_STREAM_DESCRIPTOR_CONTROL_AND_STATUS`, including the register comment and the first six visible `__SHIFT` macros.
- The include guard name and all preceding DCN 4.2.0 register field definitions are outside this chunk.
- Field behavior such as write-one-to-clear status handling, read-only bits, reset values, and legal encodings for audio format fields is not documented in this generated header.
- The code paths that decide when AZSTREAM7_1 is enabled, reset, or programmed are outside this chunk in the AMD display/audio integration code.
- Absolute MMIO address calculation depends on the matching offset header and SoC base address tables, not on this shift/mask slice alone.
