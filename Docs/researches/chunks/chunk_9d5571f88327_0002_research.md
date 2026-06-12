# Chunk Research: chunk_9d5571f88327_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_0_0_sh_mask.h`
Line range: 2378-3574

## Scope

This chunk is the tail of a generated AMD DPCS 3.0.0 register shift/mask header. It contains preprocessor-only register field definitions for the later DisplayPort/USB-C physical transmitter register banks and ends the file with the header guard `#endif`.

The chunk starts inside the final register of the preceding `RDPCSTX3` bank, then defines complete CR3, DPCSTX4/RDPCSTX4, CR4, and DPCSTX5/RDPCSTX5 field macro families. There are no functions, types, storage objects, inline helpers, or executable control paths in this line range.

## APIs And Macro Surface

The exported surface is a set of `#define` constants. Each field generally has a `__SHIFT` macro giving the bit position and a `_MASK` macro giving the already-shifted field mask. Driver code can use these constants with AMDGPU register read/write helpers from other headers and source files.

This chunk contributes 1093 macro definitions across six visible address blocks:

- `dpcssys_dpcssys_cr3_dispdec`: `DPCSSYS_CR3_DPCSSYS_CR_ADDR` and `DPCSSYS_CR3_DPCSSYS_CR_DATA`, exposing 16-bit CR address/data fields.
- `dpcssys_dpcs0_dpcstx4_dispdec`: `DPCSTX4_DPCSTX_*` transmitter-side control, clock, CBUS, interrupt, and PLL update fields.
- `dpcssys_dpcs0_rdpcstx4_dispdec`: `RDPCSTX4_*` replicated DP/PHY-side control, clock, interrupt, SRAM, scratch/spare, PHY tuning, fuse, DMCU DP-alt, and driver-access fields.
- `dpcssys_dpcssys_cr4_dispdec`: `DPCSSYS_CR4_DPCSSYS_CR_ADDR` and `DPCSSYS_CR4_DPCSSYS_CR_DATA`, again exposing 16-bit CR address/data fields.
- `dpcssys_dpcs0_dpcstx5_dispdec`: `DPCSTX5_DPCSTX_*` equivalents of the DPCSTX4 transmitter-side register fields.
- `dpcssys_dpcs0_rdpcstx5_dispdec`: `RDPCSTX5_*` equivalents of the RDPCSTX4 PHY/register/control fields.

The first visible lines also finish `RDPCSTX3_RDPCSTX_DPALT_CONTROL_REG`, defining `RDPCS_ALLOW_DRIVER_ACCESS`, `RDPCS_DRIVER_ACCESS_BLOCKED`, and `RDPCS_DPALT_CONTROL_SPARE` mask values after their shifts were partly defined just above this chunk.

## Register Field Groups

The `DPCSTX4` and `DPCSTX5` groups define the non-RDPCS transmitter controls:

- `DPCSTX_TX_CLOCK_CNTL` fields for symbol clock gating/enabling/status and LDPCS transmit clock status.
- `DPCSTX_TX_CNTL` fields for PLL update request/pending, 10-bit and 18-bit data ordering/swap, FIFO enable/start, FIFO read-start delay, and soft reset.
- `DPCSTX_CBUS_CNTL` fields for CBUS write-command delay and soft reset.
- `DPCSTX_INTERRUPT_CNTL` fields for register FIFO overflow/error clearing/masking and per-lane TX FIFO error status/masking.
- `DPCSTX_PLL_UPDATE_ADDR` and `DPCSTX_PLL_UPDATE_DATA` fields for PLL update programming.

The `RDPCSTX4` and `RDPCSTX5` groups define the larger RDPCS/PHY-facing register surface:

- Core control fields cover CBUS/SRAM/TX soft resets, four TX FIFO lane enables, aggregate FIFO enable/start, data mode select, FIFO read delay, DP-alt block status, and CR/non-DP-alt register block enables.
- Clock fields cover external reference clock enable, per-lane TX clock enables, aggregate TX clock gate/enable/status, SRAM clock gate/enable/status, and SRAM clock bypass.
- Interrupt fields cover register FIFO overflow, DP-alt disable and 4-lane toggle status/clear/mask bits, per-lane TX FIFO errors, and register/TX error clear and mask bits.
- CR, SRAM, scratch, spare, and `CNTL2` fields expose CR address/data access, memory power controls, scratch/spare registers, and DP-alt disable acknowledgements.
- `RDPCSTX_PHY_CNTL0` through `RDPCSTX_PHY_CNTL14` expose low-level DP/HDMI PHY lane, MPLL, VCO, SSC, calibration, divider, and pixel/reference clock programming fields.
- `RDPCSTX_PHY_FUSE0` through `RDPCSTX_PHY_FUSE3` expose fused EQ and PLL/DCO tuning fields for lanes 0-3.
- `RDPCSTX_PHY_RX_LD_VAL` exposes RX reference/VCO load values.
- `RDPCSTX_DMCU_DPALT_PHY_CNTL3` and `RDPCSTX_DMCU_DPALT_PHY_CNTL6` expose reserved DMCU DP-alt handoff/status fields for per-lane reset, disable, clock-ready, data-enable, request, acknowledgement, P-state, MPLL-enable, DP4, disable, disable-ack, and reference-clock signals.
- `RDPCSTX_DPALT_CONTROL_REG` exposes driver access allow/block status and spare DP-alt control bits.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time flow is normal C preprocessing: if the file's header guard was not already defined by earlier lines, these macros become visible to the including translation unit. The final `#endif` at line 3574 closes the guard opened near the top of the file.

Semantically, control flow is deferred to consumers. Downstream AMD display code chooses registers and uses each `__SHIFT`/`_MASK` pair to compose bitfield values or isolate status fields from MMIO reads. This chunk itself does not choose sequencing for PLL updates, resets, FIFO starts, DP-alt transitions, or PHY programming.

## State And Data Effects

This chunk introduces preprocessor names only. It does not allocate memory, emit executable instructions, touch MMIO, mutate global variables, or define any C data structures.

The effective state described by the macros is hardware state in DPCS transmitter instances 4 and 5 and their RDPCS PHY/register banks. Important state categories visible here include:

- clock gate/enable/status bits for symbol, TX, SRAM, and external reference clocks;
- reset controls for TX, CBUS, SRAM, PHY lane, and DP-alt paths;
- FIFO enable/start/status/error bits for four TX lanes;
- PLL/MPLL, divider, SSC, VCO, calibration, and HDMI/DP PHY tuning fields;
- fuse-derived equalization and analog tuning values;
- DMCU/driver arbitration fields around DP-alt access and block status.

## Dependencies

The chunk depends on the opening header guard and license/provenance lines from earlier in the file. The macro naming convention is also coupled to matching DPCS 3.0.0 register address definitions, typically provided by companion AMDGPU ASIC register headers rather than this `_sh_mask.h` file.

Consumer code must supply the actual register access machinery: MMIO read/write helpers, field prepare/extract helpers, register address constants, and ordering/locking rules for display hardware programming. This header only supplies bit offsets and masks.

The values are hardware-contract dependencies. Any change must match AMD's DPCS 3.0.0 register specification and the parallel lane-bank pattern established by earlier `DPCSTX0`-`DPCSTX3` and `RDPCSTX0`-`RDPCSTX3` definitions outside this chunk.

## Risks And Invariants

- The file is generated-style hardware data; hand edits risk silent register programming bugs.
- `__SHIFT` and `_MASK` definitions must remain paired and numerically consistent. A wrong mask can corrupt neighboring fields even when the shift is correct.
- Lane-bank repetition is an invariant. The DPCSTX4/RDPCSTX4 and DPCSTX5/RDPCSTX5 fields mirror earlier banks, so missing or divergent macros may break generic code that selects a bank by prefix/address.
- Many fields are multi-bit analog/PLL controls. Incorrect field widths for MPLL, SSC, VCO, divider, fuse, or EQ fields can cause link-training, clocking, or display-output failures that are hard to diagnose from software alone.
- Several macros intentionally end in names such as `..._MASK_MASK` because the hardware field itself is a mask bit. Consumers and code generators must treat this as a valid generated name, not as accidental duplication.
- The `RDPCSTX3_RDPCSTX_DPALT_CONTROL_REG` definitions at the top are partial in this chunk. The complete context for the RDPCSTX3 register group is in the previous chunk.
- The final `#endif` means this chunk closes the full header guard. Any merge or generated-header rewrite must preserve that guard structure.

## Unresolved Cross-Chunk References

- Lines before 2378 contain the file header, guard opening, and all earlier DPCSTX/RDPCSTX banks. The current chunk relies on those definitions to establish the full repeated register-bank pattern.
- The visible `RDPCSTX3_RDPCSTX_DPALT_CONTROL_REG` block begins before this chunk; only its trailing shift/mask definitions are visible here.
- Register address constants for these field masks are not in this chunk. They are expected in companion ASIC register headers and must be merged with this report for a complete per-file integration summary.
- Consumer code that programs these fields is outside this header. The ordering constraints for resets, PLL updates, FIFO start, DP-alt handoff, and DMCU/driver access arbitration cannot be inferred completely from the macro definitions alone.
