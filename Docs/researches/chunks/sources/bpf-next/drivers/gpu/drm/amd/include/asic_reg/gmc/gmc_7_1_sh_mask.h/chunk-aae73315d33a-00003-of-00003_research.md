## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_1_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for GMC 7.1 memory-controller hardware. It contains only C preprocessor constants, pairing each register field with a `*_MASK` and `*__SHIFT` value for extracting or composing fields in 32-bit MMIO register values.

Important symbols are grouped by hardware register families:

- `MC_IO_DEBUG_UP_37` through `MC_IO_DEBUG_UP_159`: repeated four-byte `VALUE0`..`VALUE3` fields with masks `0xff`, `0xff00`, `0xff0000`, `0xff000000` and shifts `0`, `8`, `16`, `24`.
- `MC_IO_DEBUG_*`: extensive PHY/debug fields for DQ/DQB, DBI, EDC, WCK, CK, address, command, WCDR, RX/TX phase, RX equalization, VREF calibration, offset calibration, clock select, self-test, and pull-up/pull-down boost settings. Most expose the same four 8-bit subfields.
- `MC_SEQ_*`: memory sequencer controls, including pipe delays, clock gating, GDDR5 power-down commands, special-register read/status, PHY broadcast masks, DVS commands, and DLL standby timing.
- `MC_DLB_*`: data-loopback or diagnostic loopback controls/status, including PRBS configuration, FIFO setup, sweep controls, write masks, and status registers.
- `MC_ARB_HARSH_*`: memory arbitration priority and throttling controls for read/write paths, grouped into high/low, bandwidth period/count/saturation, and control registers.

There are no functions, types, includes, or runtime dependencies visible here. Integration is via textual inclusion by AMDGPU register-access code that needs stable symbolic constants for bit manipulation. The naming convention encodes register and field names directly, so call sites can combine masks/shifts with register read/write helpers from elsewhere.

Risks are mostly ABI/hardware-contract risks rather than C logic risks. Any incorrect mask or shift would silently program the wrong hardware bitfield. Repeated patterns reduce conceptual complexity but increase copy/generated-data risk. Several field names include doubled `MASK_MASK` forms, such as `MC_SEQ_PHYREG_BCAST__CKE_MASK_MASK`, which appear intentional from field names containing `MASK`; consumers must use the exact macro names. The leading `fine MC_IO_DEBUG_UP_37__VALUE3_MASK` is visibly truncated in the provided chunk and should be treated as a chunk-boundary artifact, not enough evidence of a source typo.

Study notes: read this as a hardware register map, not hand-written driver logic. The common pattern is `FIELD_MASK` plus `FIELD__SHIFT`; extraction would generally be `(reg & MASK) >> SHIFT`, while insertion would shift a value and mask it. The later `MC_SEQ`, `MC_DLB`, and `MC_ARB_HARSH` sections are more semantically meaningful than the long `MC_IO_DEBUG_*` blocks because they expose control/status behavior rather than uniform debug byte lanes.
