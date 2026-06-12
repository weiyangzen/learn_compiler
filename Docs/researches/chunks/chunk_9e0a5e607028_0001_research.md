# Chunk Research: chunk_9e0a5e607028_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_1_0_sh_mask.h`
Line range: 1-2384

## Scope and Structure

This chunk is the first 2384 lines of a generated AMD DRM ASIC register bitfield header for DPCS 2.1.0. It begins with the MIT-style AMD copyright/license block and opens the include guard `_dpcs_2_1_0_SH_MASK_HEADER`, but the requested range ends before the guard is closed.

The chunk contains only preprocessor definitions and address-block comments. There are no C functions, types, variables, includes, or executable statements. The public API exposed by this chunk is a large set of `#define` constants naming register field shifts and masks for DisplayPort/USB-C related DPCS transmitter blocks.

Visible address blocks:

- `dpcssys_dpcs0_dpcstx0_dispdec` at lines 25-99.
- `dpcssys_dpcs0_rdpcstx0_dispdec` at lines 102-694.
- `dpcssys_dpcssys_cr0_dispdec` at lines 698-703.
- `dpcssys_dpcs0_dpcstx1_dispdec` at lines 707-780.
- `dpcssys_dpcs0_rdpcstx1_dispdec` at lines 783-1375.
- `dpcssys_dpcssys_cr1_dispdec` at lines 1379-1384.
- `dpcssys_dpcs0_dpcstx2_dispdec` at lines 1388-1461.
- `dpcssys_dpcs0_rdpcstx2_dispdec` at lines 1464-2056.
- `dpcssys_dpcssys_cr2_dispdec` at lines 2060-2065.
- `dpcssys_dpcs0_dpcstx3_dispdec` at lines 2069-2142.
- `dpcssys_dpcs0_rdpcstx3_dispdec` begins at line 2145 and continues beyond this chunk; this chunk stops inside `RDPCSTX3_RDPCSTX_PHY_CNTL3` masks.

## Macro API Surface

Each field is represented by a pair of macros:

- `<register>__<field>__SHIFT` gives the bit offset.
- `<register>__<field>_MASK` gives the unshifted 32-bit register mask, using `L`-suffixed hexadecimal literals.

The API is intended for existing AMDGPU register helpers that combine symbolic register addresses from companion headers with symbolic field masks/shifts from this header. Typical consumers would use these macros to compose read-modify-write values, extract status bits, or define `REG_FIELD` tables. This file itself does not define register addresses; it only defines field positions.

The naming also creates families:

- `DPCSTXn_DPCSTX_*` macros for the base DPCS transmitter programming interface.
- `RDPCSTXn_RDPCSTX_*` macros for the retimed/remote DPCS transmitter, PHY, SRAM, debug, DPALT, and fuse fields.
- `DPCSSYS_CRn_DPCSSYS_CR_*` macros for common CR address/data windows.

## Register Families and State

### `DPCSTX0` through `DPCSTX3`

Each visible `DPCSTXn` block defines the same small transmitter control surface:

- `DPCSTX_TX_CLOCK_CNTL` gates and enables symbol clocks with status bits for `DPCS_SYMCLK_CLOCK_ON` and `DPCS_SYMCLK_DIV2_CLOCK_ON`.
- `DPCSTX_TX_CNTL` exposes PLL update request/pending bits, data swap/order inversion, FIFO enable/start, FIFO read start delay, and transmitter soft reset.
- `DPCSTX_CBUS_CNTL` contains CBUS write command delay and CBUS soft reset.
- `DPCSTX_INTERRUPT_CNTL` exposes register FIFO overflow, per-lane TX FIFO error status, error clear bits, and interrupt masks.
- `DPCSTX_PLL_UPDATE_ADDR` and `DPCSTX_PLL_UPDATE_DATA` form an indirect PLL update interface.
- `DPCSTX_DEBUG_CONFIG` controls debug enable, clock/source selection, CBUS debug disable, and indexed test/debug write.

The `DPCSTX0`, `DPCSTX1`, `DPCSTX2`, and `DPCSTX3` macro sets are structurally identical in this chunk. This implies instance-indexed hardware blocks rather than distinct logic per instance.

### `RDPCSTX0` through `RDPCSTX2`

The first three `RDPCSTXn` blocks are complete in this chunk and repeat the same field layout:

- Core control: `RDPCSTX_CNTL`, `RDPCSTX_CLOCK_CNTL`, `RDPCSTX_INTERRUPT_CONTROL`, `RDPCSTX_PLL_UPDATE_DATA`, `RDPCS_TX_CR_ADDR`, `RDPCS_TX_CR_DATA`, `RDPCS_TX_SRAM_CNTL`, `RDPCSTX_SCRATCH`, `RDPCSTX_SPARE`, and `RDPCSTX_CNTL2`.
- DPALT controls: `RDPCSTX_DMCU_DPALT_DIS_BLOCK_REG`, `RDPCSTX_DMCU_DPALT_PHY_CNTL3`, `RDPCSTX_DMCU_DPALT_PHY_CNTL6`, and `RDPCSTX_DPALT_CONTROL_REG`.
- Debug controls: `RDPCSTX_DEBUG_CONFIG` and `RDPCSTX_DEBUG_CONFIG2`.
- PHY controls: `RDPCSTX_PHY_CNTL0` through `RDPCSTX_PHY_CNTL17`, plus `RDPCSTX_PHY_FUSE0` through `RDPCSTX_PHY_FUSE3` and `RDPCSTX_PHY_RX_LD_VAL`.

Important state categories visible in these fields:

- Reset state: CBUS, SRAM, TX, PHY, TCA PHY/APB, per-lane DP TX reset, DP power-gate reset, and soft reset controls.
- Clock state: external reference clock, symbol-clock-div2 per-lane enables, SRAM clock, OCLA clock, reference clock detection, DP reference clock enable/request, and MPLLB clock/divider state.
- FIFO state: TX FIFO lane enables, global FIFO enable/start, read start delay, FIFO error status, and CR convert FIFO empty/full.
- Interrupt state: register FIFO overflow, DPALT disable/4-lane toggle, per-lane TX FIFO error, clear bits, and mask bits.
- PHY lane state: per-lane reset, disable, clock-ready, data-enable, request/ack handshake, termination, inversion, equalization bypass, high-power protection, low-power detect, rate, width, receiver-detect request/result, P-state, and MPLL enable.
- PLL/MPLL state: fractional denominator/quotient/remainder, SSC peak/step/up-spread, multiplier/divider controls, SSC enable, force enable, calibration force, fractional enable, and PMIX enable.
- Fuse/calibration state: per-lane EQ main/pre/post, MPLLB V2I/frequency/charge pump values, RX VREF, DCO finetune/range, TX VBOOST, and RX load values.
- Debug/trace state: async debug selection, test clock selection, CR debug counters, OCLA source selection, generic in/out PHY buses.

### `RDPCSTX3`

The `RDPCSTX3` block starts at line 2145 and is incomplete in this chunk. Visible portions cover:

- Core control, clocks, interrupts, PLL update data, CR address/data, SRAM control, scratch/spare, FIFO status, DPALT disable block, and debug config.
- PHY controls `PHY_CNTL0`, `PHY_CNTL1`, `PHY_CNTL2`, and the start of `PHY_CNTL3`.
- Line 2384 stops at `RDPCSTX3_RDPCSTX_PHY_CNTL3__RDPCS_PHY_DP_TX1_RESET_MASK`, so remaining masks for lane 1, lane 2, lane 3, and later `RDPCSTX3` PHY/fuse/DPALT/debug registers are outside this chunk.

### `DPCSSYS_CR0` through `DPCSSYS_CR2`

The CR windows provide only:

- `DPCSSYS_CRn_DPCSSYS_CR_ADDR__RDPCS_TX_CR_ADDR` as a 16-bit field.
- `DPCSSYS_CRn_DPCSSYS_CR_DATA__RDPCS_TX_CR_DATA` as a 16-bit field.

These appear to mirror or centralize access to `RDPCS_TX_CR_ADDR` and `RDPCS_TX_CR_DATA` for each instance.

## Inferred Control Flow

There is no direct code flow in the chunk, but the field layout implies the order expected by driver code:

1. Assert or release reset bits in `DPCSTX*_DPCSTX_TX_CNTL`, `DPCSTX*_DPCSTX_CBUS_CNTL`, and `RDPCSTX*_RDPCSTX_CNTL`/`PHY_CNTL0`.
2. Enable required clocks through `DPCSTX*_DPCSTX_TX_CLOCK_CNTL` and `RDPCSTX*_RDPCSTX_CLOCK_CNTL`; poll corresponding `*_CLOCK_ON`, `*_CLK_RDY`, or `*_STABLE` status bits.
3. Configure PLL/MPLL fields through direct PHY control registers and the indirect PLL/CR address/data windows.
4. Configure per-lane PHY state, including lane power, reset, rate, width, termination, inversion, equalization, and request/ack handshakes.
5. Enable per-lane and global FIFOs, then start the FIFO and monitor error/overflow status.
6. Clear and mask interrupt/status bits using the `*_CLR` and `*_MASK` fields.
7. Optionally set DPALT ownership/blocking and debug/OCLA controls.

These are inferred hardware-programming stages from the register names only; this header does not encode sequencing constraints.

## Dependencies

This chunk depends on external code and headers for all behavior:

- Companion ASIC register offset headers must define the register addresses that pair with these `_SHIFT` and `_MASK` macros.
- AMDGPU/DC register-access helpers are expected to consume these constants for MMIO/indirect register programming.
- Hardware documentation or generated register databases define the authoritative meaning of each bitfield.
- The rest of this header after line 2384 is required to complete the include guard and the remaining `RDPCSTX3`/later instance definitions.

No local includes are present in this range, and no symbols from other headers are referenced directly.

## Risks and Edge Cases

- The file is generated-style data with high repetition. Manual edits risk instance skew, especially where `DPCSTX0/1/2/3` and `RDPCSTX0/1/2/3` should stay layout-identical.
- Several field names contain `MASK_MASK` because the hardware field itself is named `*_MASK`. This is intentional but easy for humans or scripts to misread.
- Some fields are status or handshake bits while others are controls, but the macros do not encode access type, volatility, write-one-to-clear behavior, or polling requirements.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` depend on consumers using appropriate unsigned 32-bit arithmetic when composing values.
- The chunk boundary cuts through `RDPCSTX3_RDPCSTX_PHY_CNTL3`; treating this chunk as a standalone header would be invalid because it lacks the remainder of that register's masks and the final `#endif`.
- The `RDPCSTX*_RDPCSTX_PLL_UPDATE_DATA` field is only a 1-bit mask, while `DPCSTX*_DPCSTX_PLL_UPDATE_DATA` is 32 bits. This asymmetry may be intentional hardware design, but it is a visible point to verify against companion address/register documentation before assuming equivalent PLL-update semantics.
- DPALT fields include driver access blocking and DMCU force/block controls. Incorrect programming could race firmware or alternate-mode ownership; sequencing must be validated in consuming driver code.

## Unresolved Cross-Chunk References

- Lines after 2384 complete `RDPCSTX3_RDPCSTX_PHY_CNTL3` and define subsequent `RDPCSTX3` PHY control, fuse, DPALT, and debug fields.
- The final include guard close is outside this chunk.
- Register address definitions for all names in this chunk are not present here and must be found in companion ASIC register headers.
- Actual driver call sites that use these masks are outside this file; they are needed to confirm field access modes, polling timeouts, and firmware/DPALT ownership sequencing.
- Later chunks may contain `DPCSTX4`, `RDPCSTX4`, or additional CR blocks; this chunk establishes a repeated pattern but does not prove the full instance count.
