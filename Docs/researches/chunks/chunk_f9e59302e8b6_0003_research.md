# Chunk Research: chunk_f9e59302e8b6_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_offset.h`
Line range: 5137-6193

## Scope

This chunk is the final large section of the DCN 2.0.1 ASIC register offset header. It contains C preprocessor constants only: memory-mapped register offsets named with `mm...`, their companion `..._BASE_IDX` constants, and indirect/indexed Azalia audio codec offsets named with `ix...`.

The range starts inside the preceding `dce_dc_dio_dout_i2c_dispdec` block at the tail of the DC I2C register list and then covers DIO miscellaneous registers, HPD blocks 0-1, DP AUX blocks 0-1, DIG/HDMI/AFMT blocks 0-1, DP blocks 0-1, DCIO/DCIO chip GPIO and PHY registers, Azalia output endpoints 0-1, Azalia input endpoints 0-1, and the file-closing `#endif`.

## APIs And Data Defined

- The chunk defines about 592 register offset symbols and 404 `..._BASE_IDX` symbols. Every visible `..._BASE_IDX` value is `2`.
- The first lines complete I2C constants from the previous block: `mmDC_I2C_TRANSACTION3`, `mmDC_I2C_DATA`, `mmDC_I2C_EDID_DETECT_CTRL`, and `mmDC_I2C_READ_REQUEST_INTERRUPT`.
- `dce_dc_dio_dio_misc_dispdec` defines DIO scratch, memory power, clock, soft-reset, HDMI RX status timer, and generic interrupt registers such as `mmDIO_SCRATCH0..7`, `mmDIO_MEM_PWR_CTRL*`, `mmDIO_CLK_CNTL*`, `mmDIG_SOFT_RESET`, and `mmDIO_GENERIC_INTERRUPT_*`.
- `dce_dc_dio_hpd0_dispdec` and `dce_dc_dio_hpd1_dispdec` define five hot-plug-detect registers per instance: interrupt status/control, HPD control, fast-train control, and toggle filter control.
- `dce_dc_dio_dp_aux0_dispdec` and `dce_dc_dio_dp_aux1_dispdec` define 14 AUX-channel registers per instance for AUX control, software control/status/data, link-service status/data, interrupt control, arbitration, and DPHY TX/RX controls/status.
- `dce_dc_dio_dig0_dispdec` and `dce_dc_dio_dig1_dispdec` define matching DIG stream-encoder register banks. The visible families include front-end/back-end control, output CRC, clock/test/random patterns, FIFO status, HDMI control/status/audio/ACR/VBI/infoframe/generic-packet controls, AFMT audio metadata/status/CRC/ramp registers, TMDS controls, lane enable, and packet control 5.
- `dce_dc_dio_dp0_dispdec` and `dce_dc_dio_dp1_dispdec` define matching DisplayPort register banks. The visible families include link control, pixel format, MSA colorimetry/timing/misc/VBID, video stream timing/N/M, link framing, DPHY training/symbol/8b10b/PRBS/scrambler/CRC/fast-training controls, secondary-data-packet controls, MST MSE rate/SAT/link timing/status registers, DSC controls, DB control, metadata transmission, and DSC bytes-per-pixel.
- `dce_dc_dcio_dcio_dispdec` defines common DCIO and UNIPHY controls such as `mmDC_GENERICA`, `mmUNIPHYA_*`, `mmUNIPHYB_*`, `mmDCIO_WRCMD_DELAY`, `mmDC_PINSTRAPS`, `mmDCIO_CLOCK_CNTL`, and `mmDCIO_SOFT_RESET`.
- `dce_dc_dcio_dcio_chip_dispdec` defines DDC1/DDC2 GPIO mask/A/en/Y registers, HPD GPIO mask/A/en/Y registers, pad strength, AUX PHY control, AUX GPIO controls 1-5, and `mmAUXI2C_PAD_ALL_PWR_OK`.
- `azf0endpoint0_endpointind` and `azf0endpoint1_endpointind` define duplicated output-audio endpoint indirect offsets for converter parameters/controls, pin parameters/controls, audio descriptors, sink info, channel-status overrides, LPIB snapshots, coding/format/wireless/keepalive controls, and audio enable/disable/format-change interrupt status.
- `azf0inputendpoint0_inputendpointind` and `azf0inputendpoint1_inputendpointind` define duplicated input-audio endpoint indirect offsets for input converter controls, input pin controls, channel allocation, hot-plug, unsolicited response, configuration default, LPIB snapshots, input status control, and infoframe.

## Control Flow

There is no executable control flow in this chunk. It is a generated-style register map that contributes constants used by other AMD display driver code.

Runtime control flow reaches these values when DCN201 display code includes this header and expands register-list macros. For example, DCN201 resource construction includes this header alongside `dcn_2_0_1_sh_mask.h`; IRQ service code builds register addresses with macros of the form `BASE(mm..._BASE_IDX) + mm...`; clock-manager code uses similar `SR(reg_name)` expansion for offset-table registers. HPD interrupt entries, AUX/DDC operations, stream encoder programming, DP link setup, HDMI/AFMT packet programming, GPIO translation, and audio endpoint programming are handled by consuming modules, not by this header.

## State And Data Effects

- The chunk creates compile-time constants only. It allocates no storage, mutates no runtime state, and does not directly touch hardware.
- The constants are state-critical indirectly: consumers use them as hardware register addresses or indirect indices. A wrong value can cause writes to the wrong display, audio, GPIO, PHY, interrupt, or link-training register.
- The repeated `..._BASE_IDX 2` values tie these offsets to the correct SOC15 base-address segment in consumers that compute addresses via `BASE(mmREG_BASE_IDX) + mmREG`.
- The duplicated instance blocks encode per-instance state separation: DIG0/DP0/HPD0/AUX0 and DIG1/DP1/HPD1/AUX1 have parallel register names and offset ranges, with instance 1 using later offsets or explicit base-address comments.
- The `ixAZF0...` symbols are not memory-mapped `mm` offsets. They are endpoint-indirect codec indices and must be used through the Azalia indirect access path expected by the audio code.

## Dependencies

- The header depends on its surrounding include guard, which closes with the visible `#endif` at line 6193.
- Consumers depend on matching shift/mask definitions from `dcn_2_0_1_sh_mask.h`; this chunk supplies offsets but not field masks or shifts.
- DCN201 code includes this file in at least `display/dc/resource/dcn201/dcn201_resource.c`, `display/dc/irq/dcn201/irq_service_dcn201.c`, and `display/dc/clk_mgr/dcn201/dcn201_clk_mgr.c`.
- Address computation depends on SOC base constants such as `DMU_BASE__INST0_SEG...` and the driver `BASE(...)`, `SR(...)`, or `SRI(...)` macros outside this chunk.
- Functional users are spread across display subsystems: DCE/DCN AUX and I2C helpers, GPIO translation, link encoder/stream encoder code, IRQ service code, clock/power management, and audio/Azalia handling.
- The register names and offset layout must remain synchronized with the hardware specification for DCN 2.0.1 and with any generated register-list macros that paste block, instance, and register names together.

## Risks And Invariants

- The chunk begins mid-block. Lines 5137-5144 are the tail of `dce_dc_dio_dout_i2c_dispdec`; the block comment and earlier I2C registers are outside the requested range.
- The `mm` and `ix` namespaces have different access semantics. Treating `ixAZF0...` endpoint indices as direct MMIO offsets would be a serious bug.
- Register instance symmetry is an important invariant. DIG0/DIG1, DP0/DP1, AUX0/AUX1, HPD0/HPD1, and Azalia endpoint 0/1 blocks are intentionally parallel; accidental edits to only one side can break one connector path while leaving the other functional.
- The `_BASE_IDX` constants must stay paired with their matching offset symbols. Consumers often paste names mechanically, so missing or mismatched base-index macros can produce compile failures or wrong address generation.
- Many offsets are non-contiguous. Gaps are hardware-defined and should not be collapsed by formatters or regenerators.
- Several names are reused across older DCE/DCN generations with different numeric offsets. Including the wrong generation header can compile but program incorrect registers.
- Because this looks generated from an ASIC register database, manual changes are high risk unless validated against the generator or hardware register specification.

## Unresolved Cross-Chunk References

- The beginning of the `dce_dc_dio_dout_i2c_dispdec` address block is before line 5137, so the full I2C register group must be merged with the previous chunk.
- Field-level semantics for each register are outside this file and require `dcn_2_0_1_sh_mask.h` plus the consuming code paths.
- The actual register-list macros that select these symbols for link encoders, stream encoders, AUX/I2C, GPIO, IRQ, and audio are outside this range.
- The hardware base-address tables used by `BASE(mm..._BASE_IDX)` are defined outside this header.
- The generation source for these offsets is not visible in this chunk.
