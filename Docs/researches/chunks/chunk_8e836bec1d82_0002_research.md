# Chunk Research: chunk_8e836bec1d82_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_0_0_sh_mask.h`  
Line range: 2380-3912

## Scope

This chunk is the tail portion of a generated AMD DPCS 2.0.0 register shift/mask header. It exports C preprocessor constants only; there are no functions, structs, inline helpers, runtime branches, or data allocations in this range. The visible API is a set of `#define` names following the pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers combine these constants with register addresses from companion `*_offset.h` or similar generated headers and with DRM/AMDGPU register read/write helpers to pack, mask, and decode hardware register fields.

The chunk contains 1397 visible `#define` entries. It starts in the middle of the `RDPCSTX3_RDPCSTX_PHY_CNTL11` register field list and ends with the header guard `#endif`.

## API Surface

The exported macros cover the following visible address/register groups:

- Partial `RDPCSTX3` PHY tail: `RDPCSTX3_RDPCSTX_PHY_CNTL11` through `PHY_CNTL14`, `PHY_FUSE0` through `PHY_FUSE3`, `PHY_RX_LD_VAL`, DMCU DPALT reserved controls, and `DPALT_CONTROL_REG`.
- `DPCSSYS_CR3` and `DPCSSYS_CR4`/`CR5` CR address/data ports: `DPCSSYS_CRn_DPCSSYS_CR_ADDR` and `DPCSSYS_CRn_DPCSSYS_CR_DATA`, each exposing 16-bit `RDPCS_TX_CR_ADDR` or `RDPCS_TX_CR_DATA` fields.
- `DPCSRX` receive-side controls for `dpcssys_dpcs0_dpcsrx_dispdec`: PHY reset, RX symbol clocks, RX lane/FIFO controls, CBUS timing/reset, register/RX FIFO error reporting, index-mode address/data access, and debug configuration.
- `DPCSTX4` non-RD transmitter controls for `dpcssys_dpcs0_dpcstx4_dispdec`: TX symbol clock, TX FIFO/data ordering/PLL update controls, CBUS reset/timing, interrupt status/masking, PLL update address/data, and debug config.
- `RDPCSTX4` transmitter/PHY controls for `dpcssys_dpcs0_rdpcstx4_dispdec`: reset, FIFO, register-block gating, clocks, interrupts, PLL update data, CR access, SRAM/memory power, scratch, DMCU DPALT block controls, debug, full PHY control, PHY fuse, RX load, DMCU DPALT reserved state, and driver-access control.
- `DPCSTX5` and `RDPCSTX5` equivalents for transmitter instance 5, mirroring the visible instance-4 register layout with `...4...` prefixes changed to `...5...`.

The `DPCSTX4` and `DPCSTX5` blocks expose identical field concepts: symbol clock gate/enable/on status, PLL update request/pending, data swap/order inversion, FIFO enable/start/delay, soft reset, CBUS write delay/reset, FIFO/register error bits, interrupt masks, PLL update address/data, and debug clock selection.

The `RDPCSTX4` and `RDPCSTX5` blocks are larger and expose PHY-facing fields:

- Global TX/RDPCS state: CBUS/SRAM/TX soft resets, per-lane FIFO enable, FIFO start/read delay, CR/non-DPALT register block enables, DPALT block status.
- Clock state: external refclk, per-lane `SYMCLK_DIV2` enables, shared div2 clock gate/enable/on, SRAM clock gate/enable/on, and SRAM clock bypass.
- Interrupt/error state: register FIFO overflow, DPALT disable/4-lane toggles, per-lane TX FIFO errors, clear bits, and masks.
- Memory/power state: SRAM power disable/force/state, fuse repair fields, PDP/HD memory power bits, LIVMIN SRAM disable, POFF, and FISO.
- Debug state: debug enable, async/test-clock selection, CR count max/current/expire.
- PHY reset and mode state: main PHY reset, TCA PHY/APB reset, test powerdown, DTB output, HDMI mode enable, ref range, TX VBOOST, RTUNE request/ack, CR mux selection, ref clock detect, SRAM init/load done, SRAM bypass.
- PHY power-gating state: PG mode, PCS/PMA/ANA power enables and stable bits, DP power-gate reset.
- PHY loopback and lane state: DP4 POR, per-lane RX-to-TX parallel loopback, per-lane TX-to-RX serial loopback, per-lane TX reset/disable/clock-ready/data-enable/request/ack.
- Electrical controls: per-lane termination, inversion, EQ bypass, HP protection, DCC trims, EQ main/pre/post cursor settings, TX boost, TX level, TX width, and misc TX calibration bits.
- MPLLB controls: SSC peak/stepsize/up-spread, FRACN denominator/remainder, multiplier/dividers, div5/word-div2/TX clock divider/state/SSC enable, div multiplier/clock enable/force/init-cal-disable, calibration force, FRACN enable, and PMIX enable.
- Fuse fields: per-lane EQ fuse values plus MPLLB V2I/frequency/charge-pump and DCO finetune/range fields.
- DMCU DPALT reserved shadow fields: per-lane reset/disable/clock-ready/data-enable/request/ack, per-lane pstate/MPLL enable, DPALT 4-lane/disable/disable-ack, refclk enable/request.
- Driver/firmware access arbitration: allow-driver-access, driver-access-blocked, and spare bits.

## Control Flow

There is no executable control flow in this chunk. The only ordering is declarative:

1. A partial `RDPCSTX3` register tail is completed.
2. CR3 access macros are emitted.
3. DPCSRX receive-side macros are emitted.
4. Instance-4 TX and RDPCS TX/PHY macros are emitted.
5. CR4 access macros are emitted.
6. Instance-5 TX and RDPCS TX/PHY macros are emitted.
7. CR5 access macros are emitted.
8. The header guard is closed.

Runtime sequencing is imposed by external driver code using these masks. The field names imply expected hardware flows, such as asserting resets before enabling clocks/FIFOs, requesting PLL updates then polling pending bits, clearing FIFO errors with clear bits, and coordinating DPALT/driver access through allow/block bits, but this header does not enforce any of those sequences.

## State Model

The macros model packed 32-bit register state. Most state is hardware-owned or mixed read/write state represented by bit positions and masks:

- Reset state: PHY, CBUS, SRAM, TX, RX, TCA PHY/APB, and soft reset bits.
- Clock state: symbol clocks, div2 clocks, SRAM clock, external reference clock, reference clock detection, and clock-on status bits.
- FIFO state: per-lane enables, global FIFO enable/start, read-start delay, overflow/error status, clear, and mask bits.
- PLL/MPLLB state: update request/pending, multiplier/divider, SSC, FRACN, calibration, force, and state bits.
- DPALT state: disable, 4-lane mode, disable acknowledgements, block status, DMCU reserved lane-control mirrors, and driver access arbitration.
- PHY lane state: per-lane reset/disable/ready/data/req/ack, loopback, termination, inversion, equalization, boost, width, and level fields.
- Power and memory state: PCS/PMA/ANA power enable/stable bits, memory power controls, SRAM init/load completion, and fuse repair fields.
- Debug state: debug mux enables and selectors, test-debug write enable, CR count fields.

Because this is a macro header, it stores no software state itself. State consistency depends on callers applying the correct mask/shift pair against the intended register instance.

## Dependencies and Integration

This file depends only on the C preprocessor and the enclosing include guard from earlier lines. It does not include other headers in this chunk.

External dependencies are implicit:

- Register-address definitions for the same DPCS 2.0.0 block, usually from a companion offset header.
- AMDGPU/DC register access helpers that read, modify, and write hardware registers.
- Driver logic that knows which instance prefix (`DPCSTX4`, `RDPCSTX4`, `DPCSTX5`, `RDPCSTX5`, `DPCSRX`, `DPCSSYS_CRn`) corresponds to the active PHY/link.
- Hardware programming sequences for DPCS TX/RX, DPALT, PLL, memory power, and PHY lane controls.

The `DPCSTX4`/`RDPCSTX4` and `DPCSTX5`/`RDPCSTX5` macro families appear mechanically duplicated. That is useful for instance-specific register access but raises the need for driver code to select matching address and mask prefixes together.

## Risks

- The chunk starts with only the mask tail of `RDPCSTX3_RDPCSTX_PHY_CNTL11`; the matching shift macros and earlier masks for that register are outside this line range. A chunk merge must preserve the preceding chunk to avoid documenting `RDPCSTX3` incompletely.
- Many names include both a field suffix `..._MASK` and the generated suffix `_MASK`, producing identifiers such as `DPCS_REG_FIFO_ERROR_MASK_MASK` and `DPCS_RX_FIFO_ERROR_MASK_MASK`. This is expected generated naming, but it is easy for humans or scripts to confuse field-name `MASK` with macro-suffix `MASK`.
- Several fields are status/ack/pending/stable bits mixed beside writable request/enable/reset bits in the same register families. Incorrect read-modify-write handling can accidentally clear or toggle state if callers do not respect hardware semantics.
- `RDPCS_ALLOW_DRIVER_ACCESS` and `RDPCS_DRIVER_ACCESS_BLOCKED` imply arbitration with DMCU/firmware or DPALT ownership. Misuse can race firmware-controlled access paths.
- The repeated instance-4 and instance-5 blocks are nearly identical; copy/paste or macro-prefix mismatches in driver code could apply a mask for one instance to another instance's register address.
- Large masks such as `0xFFFFFFFFL`, `0x80000000L`, and other `L`-suffixed constants rely on caller expression types. Existing kernel macro usage generally handles this, but signedness warnings or unintended sign extension are possible if these constants are used in narrow or signed contexts.
- This generated header does not encode access width, read-only/write-only semantics, reset values, or side effects. The field names alone are insufficient for safe programming of clear, pending, stable, and ack bits.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of the file, the include guard open, earlier DPCSTX/RDPCSTX instances, and the missing `RDPCSTX3_RDPCSTX_PHY_CNTL11` shift definitions plus earlier masks. This chunk cannot independently describe all `RDPCSTX3` APIs.
- Companion address/offset definitions are not visible here. To connect these masks to concrete MMIO locations, the merged report should reference the matching DPCS 2.0.0 offset header.
- Driver call sites that use these macros are outside this source file. Access direction, sequencing, and side effects must be inferred from AMDGPU/DC code and hardware documentation, not from this mask header alone.
- The file ends in this chunk with `#endif`, so there is no later source content in this file after line 3912. Cross-file consumers remain unresolved.
