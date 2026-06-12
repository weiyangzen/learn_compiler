# Chunk Research: chunk_d91473e2dc09_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 1-2382

## Scope

This chunk is the opening slice of the generated DCN 4.1.0 shift/mask header. It opens the `_dcn_4_1_0_SH_MASK_HEADER` include guard and defines preprocessor constants for register bit positions and bit masks.

The range is data-only C preprocessor content. It contains no structs, functions, enums, inline helpers, or executable statements. Visible address blocks cover DCCG clocking and DTO fields, empty DC perfmon block markers, DMU FGSEC security fields, DMU RBBMIF timeout/status fields, and the beginning of the DMU IHC interrupt status/destination field map. The requested range ends inside `DCPG_INTERRUPT_DEST2`, after the first visible mask definition for domain 16 power-up destination.

## APIs And Data Defined

- The public API surface is a large set of `#define` constants named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` constants provide field bit offsets, usually in hexadecimal bit-position form such as `0x0`, `0x10`, or `0x1f`.
- `_MASK` constants provide 32-bit field masks with an `L` suffix, including narrow one-bit masks, packed multi-bit fields, and full-width data fields such as `0xFFFFFFFFL`.
- Lines 1-2382 contain 2,178 visible `#define` directives, including the include guard. The chunk contains 179 visible register comment markers.
- The API is intended to be paired with `dcn_4_1_0_offset.h`; offset macros identify registers while this header identifies the fields inside those registers.

Major visible register families include:

- DCCG clock and DTO controls: `DENTIST_DISPCLK_CNTL`, PHY PLL pixel-clock resync controls for PHY PLL A-G, DP DTO enable/phase/modulo fields, DSCCLK/DPPCLK DTO params and DB-enable controls, DPSTREAMCLK, DTBCLK, HDMISTREAMCLK, HDMI character clocks, AOMCLK, REFCLK/DPREFCLK, DISPCLK/DPPCLK clock gating delays, and DISPCLK frequency-ramp/error-detect fields.
- DCCG gate, reset, and status registers: `DCCG_GATE_DISABLE_CNTL` through `DCCG_GATE_DISABLE_CNTL6`, `DCCG_SOFT_RESET`, `DCCG_GLOBAL_FGCG_REP_CNTL`, `DC_MEM_GLOBAL_PWR_REQ_CNTL`, `DCCG_DISP_CNTL_REG`, CAC status registers, force symbol-clock disable, PSP force-on, and test-clock selection.
- Pixel and OTG-related clock fields: `OTG0_PIXEL_RATE_CNTL` through `OTG5_PIXEL_RATE_CNTL`, corresponding PHYPLL pixel-rate controls, `OTG_PIXEL_RATE_DIV`, DIO FIFO error/status fields, and per-OTG DP DTO enable/status controls.
- DCCG VSYNC counter and interrupt fields: VSYNC latch values for OTG0-OTG5, `DCCG_VSYNC_CNT_CTRL`, `DCCG_VSYNC_CNT_INT_CTRL`, and DCCG latch interrupt destination fields.
- DMU security and RBBMIF fields: `SECURE_GROUP0_CONFIG` through `SECURE_GROUP7_CONFIG`, `SECURE_INTERRUPT0_INFO0/1`, `DMCUB_RBBMIF_SEC_CNTL`, RBBMIF timeout configuration/status, timeout disable bits for clients 0-39, and RBBMIF invalid-access/status flags.
- IHC GPU timer and interrupt status chain: GPU timer start/read fields, `DISP_INTERRUPT_STATUS` through `DISP_INTERRUPT_STATUS_CONTINUE25`, plus destination registers for DCCG, DMU, DMU2, DCPG, and the start of DCPG2.

## Control Flow

There is no runtime control flow in this chunk. The constants influence runtime behavior only through macro expansion in DCN 4.1.0 display code.

The typical consuming flow is:

1. A DCN 4.1.0 implementation includes both `dcn_4_1_0_offset.h` and `dcn_4_1_0_sh_mask.h`.
2. Register-field helper macros paste register and field tokens into the names defined here.
3. The matching offset header supplies the MMIO register address, while this header supplies the shift and mask used to read, write, or update a specific field.
4. AMD display helper code then performs MMIO reads/writes or masked updates against clock, interrupt, security, timeout, power, and reset registers.

Incorrect shift or mask values can therefore change later control flow indirectly: polling a done bit may wait on the wrong bit, a write may enable/disable the wrong clock gate, or interrupt routing code may acknowledge or mask the wrong interrupt source.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware access.
- Its constants define compile-time field layout for hardware MMIO registers.
- Consumer writes can affect display clock dividers, DTO phases/modulos, clock gate disable bits, soft resets, audio DTO source/phase/module state, PHY pixel-clock resync enables, OTG pixel-rate controls, VSYNC latch/counter control, DMU security policy, RBBMIF timeout behavior, interrupt status acknowledgement/masking, and interrupt destination routing.
- Consumer reads can observe status bits such as clock-change done toggles, DTO enable status, DIO FIFO errors, CAC status, RBBMIF timeout/invalid-access state, GPU timer values, and chained display interrupt status.
- Several fields are full-width data payloads rather than packed subfields, for example DTO phase/modulo, CAC status, VSYNC latch values, and GPU timer read/latch values.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h` is the matching register-offset header. This chunk supplies field layouts but not register addresses.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c` includes this header for DCN 4.0.1/4.1.0 resource register setup.
- `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr.c` includes this header for clock-manager register field access.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn401/irq_service_dcn401.c` includes this header for interrupt source/status mapping.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn401.c` includes this header for DMUB-facing register field definitions.
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_translate_dcn401.c` and `hw_factory_dcn401.c` also include it for GPIO-related register translation/factory setup.
- The actual accessor macros and MMIO helpers are outside this chunk, in AMD display register helper infrastructure and the DCN401 implementation files that include the generated headers.

## Risks And Invariants

- Numeric fidelity is the central invariant. A one-bit shift or mask error can compile cleanly while targeting the wrong hardware field.
- The naming convention is part of the API. Token-pasting consumers depend on exact register and field spellings, including generated spellings such as `SEC_INT_SROUCE_ID`, `DCCG_AUDIO_DTO0_MODULE`, and awkward names like `RBBMIF_TIMEOUT_MASK_MASK`.
- `_SHIFT` and `_MASK` macros must remain paired for each field. This chunk ends mid-register, so chunk-local validation must not treat the visible `DCPG_INTERRUPT_DEST2` imbalance as a whole-file error.
- Some fields intentionally share the same shift and mask. For example, `DCCG_VSYNC_CNT_INT_CTRL` defines interrupt status and interrupt clear names at the same bit positions, reflecting read/clear semantics in one register.
- One-bit enable, status, clear, and mask fields often sit next to multi-bit source-select or count fields. Replacing a masked update with an unmasked write in consuming code would be high risk because many unrelated controls share the same 32-bit register.
- Full-width `0xFFFFFFFFL` fields should be treated as complete register payloads; applying additional shift/mask assumptions can truncate DTO, timer, latch, or status values.
- This generated header opens an include guard in this chunk but the closing `#endif` is far later in the full file, so lines 1-2382 are not a standalone compilable header.
- The empty `dcperfmon0`, `dcperfmon1`, and `dmu_dcperfmon` address-block markers are not dead code in this context; they preserve generated block ordering even though no field macros appear under them in this slice.

## Unresolved Cross-Chunk References

- The remainder of `DCPG_INTERRUPT_DEST2` begins immediately after line 2382, including masks for domains 17-25 and power-down destination fields.
- Later interrupt destination families visible in the full file, such as MMHUBBUB, WB, DCHUB, DPP, MPC, OPP, OPTC/OTG, DIG, I2C/DDC/HPD, HDCP, DIO/DCIO, AZ, AUX, DSC, and HPO destinations, are outside this requested range.
- The closing include guard and most of the full 145,870-line generated mask header are outside this chunk.
- Register addresses, base indexes, and absolute MMIO calculation require the matching `dcn_4_1_0_offset.h` and consumer helper macros.
- Runtime semantics for individual field values, such as enumerated source-select meanings or exact interrupt clear behavior, require hardware documentation or the DCN401 consumer code; this chunk only exposes bit positions and masks.
