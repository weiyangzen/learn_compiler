# Chunk Research: chunk_ba7c018373b5_0035

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 82628-84979

## Scope

This chunk is a generated AMD NBIO 7.7.0 register shift/mask header segment. It contains preprocessor constants only: no functions, structs, variables, or executable statements. The constants define bit positions (`__SHIFT`) and bit masks (`_MASK`) for two adjacent register address blocks:

- The tail of `nbio_pcie4_pcieport`, using `BIFP4_0_*` names for PCIe port 4 receive/link-control/transaction/flow-control registers.
- The start of `nbio_pcie0_pciedir`, using `BIF0_*` names for PCIe direction/common, performance, strap, PRBS, and software-reset registers.

The exact chunk begins in the middle of the `BIFP4_0_PCIE_RX_CREDITS_ALLOCATED_P` group at line 82628. Its comment and first `RX_CREDITS_ALLOCATED_PD__SHIFT` line are immediately above the chunk at lines 82626-82627. The exact chunk ends in the middle of the `BIF0_SWRST_COMMAND_1` group at line 84979; the remaining fields and masks for that register continue after the chunk.

## APIs And Constants

The public interface is the macro namespace consumed by AMDGPU register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, raw mask tests, and SOC15 register accessors. Each register field normally has two constants:

- `<REGISTER>__<FIELD>__SHIFT` gives the low bit position.
- `<REGISTER>__<FIELD>_MASK` gives the mask in the 32-bit register value.

Important `BIFP4_0` groups in this chunk include:

- RX flow-control credit accounting: `BIFP4_0_PCIE_RX_CREDITS_ALLOCATED_{P,NP,CPL}` define posted, non-posted, and completion header/data credit fields.
- Error injection and counters: `BIFP4_0_PCIEP_ERROR_INJECT_PHYSICAL`, `BIFP4_0_PCIEP_ERROR_INJECT_TRANSACTION`, and `BIFP4_0_PCIEP_NAK_COUNTER` expose physical-layer and transaction-layer injection knobs plus NAK counters.
- Link control and training: `BIFP4_0_PCIE_LC_CNTL`, `LC_TRAINING_CNTL`, `LC_LINK_WIDTH_CNTL`, `LC_N_FTS_CNTL`, `LC_SPEED_CNTL`, `LC_STATE0` through `LC_STATE5`, and `LC_CNTL2` through `LC_CNTL12` cover LTSSM/link reset, ASPM/L1/L23 behavior, speed changes, width reconfiguration, equalization, lane state, save/restore, and link management masking.
- PCIe straps and low-power substates: `BIFP4_0_PCIEP_STRAP_LC`, `STRAP_MISC`, `STRAP_LC2`, `BIFP4_0_PCIE_LC_L1_PM_SUBSTATE*`, and `BCH_ECC_CNTL`.
- TX and flow-control state: `BIFP4_0_PCIE_TX_SEQ`, `TX_REPLAY`, `TX_ACK_LATENCY_LIMIT`, `TX_CREDITS_*`, `TX_VENDOR_SPECIFIC`, `TX_NOP_DLLP`, `TX_REQUEST_NUM_CNTL`, and `PCIE_FC_*`.

Important `BIF0` groups in this chunk include:

- PCIe common control and status: `BIF0_PCIE_RESERVED`, `SCRATCH`, NAK counters, `PCIE_CNTL`, `CONFIG_CNTL`, `DEBUG_CNTL`, `RX_CNTL{2,4,5}`, `COMMON_AER_MASK`, `CI_CNTL`, and `BUS_CNTL`.
- Link state/status and capture: `BIF0_PCIE_LC_STATE6` through `LC_STATE11`, `LC_STATUS1/2`, `WPR_CNTL`, and `RX_LAST_TLP0` through `RX_LAST_TLP3`.
- Sideband/SDP/CLKREQ controls: `BIF0_PCIE_I2C_REG_*`, `CFG_CNTL`, `LC_PM_CNTL*`, `P_*`, `RX_AD`, `SDP_CTRL*`, `NBIO_CLKREQb_MAP_CNTL*`, and SDP slave attribute controls.
- Performance counters: `BIF0_PCIE_PERF_COUNT_CNTL`, `PERF_CNTL_TXCLK1` through `TXCLK6`, counter registers, and LC/CI event port select masks.
- Straps and PRBS: `BIF0_PCIE_STRAP_F0`, `STRAP_NTB`, `STRAP_MISC*`, `STRAP_PI`, `STRAP_I2C_BD`, `PRBS_CLR`, `PRBS_STATUS*`, `PRBS_MISC`, `PRBS_USER_PATTERN`, bit-count registers, and `PRBS_ERRCNT_0` through `PRBS_ERRCNT_15`.
- Software reset: `BIF0_SWRST_COMMAND_STATUS`, `BIF0_SWRST_GENERAL_CONTROL`, `BIF0_SWRST_COMMAND_0`, and the first fields of `BIF0_SWRST_COMMAND_1`.

## Control Flow

There is no runtime control flow in this chunk. All behavior is indirect: C code includes this header and uses the macros to compose read-modify-write operations against NBIO PCIe registers. The relevant includer found for this ASIC header is `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c`, which includes both `nbio_7_7_0_offset.h` and this shift/mask header.

Typical runtime control flow outside this chunk is:

1. Select a register address macro from `nbio_7_7_0_offset.h`, for example `regBIF0_PCIE_CNTL2`.
2. Read the register through `RREG32_SOC15`, `RREG32_PCIE_PORT`, or an equivalent AMDGPU accessor.
3. Set, clear, or extract fields using the shift/mask macro from this header.
4. Write the updated value back through `WREG32_SOC15`, `WREG32_PCIE_PORT`, or an equivalent accessor.

The chunk itself does not enforce ordering, synchronization, reset sequencing, field validity, or register access permissions.

## State

No software state is stored in the header. The state represented by these constants lives in hardware MMIO registers:

- `BIFP4_0_*` fields map to PCIe port 4 register state, including link-training state machines, speed/width negotiation, equalization coefficients, credit accounting, error-injection controls, and flow-control counters.
- `BIF0_*` fields map to PCIe direction/common state for port 0, including common controls, last received TLP capture registers, performance counters, straps, PRBS test state, and software reset state.

The companion offset header places the `BIFP4_0_*` registers around offsets `0x411080` through `0x4111ad` and starts `nbio_pcie0_pciedir` at base address comment `0x11180000`, with `BIF0_*` offsets starting at `0x420000`. The reset registers covered here begin at `regBIF0_SWRST_COMMAND_STATUS` offset `0x420100`.

## Dependencies

Direct dependencies:

- C preprocessor inclusion by users of NBIO 7.7.0 register fields.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h` for the matching `reg...` address macros and `_BASE_IDX` constants.
- AMDGPU register helper macros and accessors, including `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, `WREG32_PCIE_PORT`, and `SOC15_REG_OFFSET`.

Observed code dependency:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes this header and uses nearby `BIF0` shift/mask definitions for NBIO setup, clock gating, and light sleep. For example, `BIF0_PCIE_CNTL2__SLV_MEM_LS_EN_MASK` is in this chunk and is used when toggling medium-grain light sleep. Some related fields used by the same C file, such as `BIF0_CPM_CONTROL__*` and `BIF0_PCIE_TX_POWER_CTRL_1__*`, are outside this chunk.

## Risks

- Generated-header integrity is the central risk. A wrong shift or mask silently programs the wrong hardware bits and can affect PCIe link training, ASPM/L1 substates, flow control, resets, error handling, or performance counters.
- The chunk starts and ends inside register groups. Reviewing or editing only this range can miss paired definitions immediately outside the chunk: `BIFP4_0_PCIE_RX_CREDITS_ALLOCATED_P__RX_CREDITS_ALLOCATED_PD__SHIFT` precedes the chunk, while most `BIF0_SWRST_COMMAND_1` fields and all of its masks follow the chunk.
- `BIFP4_0` and `BIF0` names refer to different PCIe blocks. Accidentally pairing a field macro from this header with the wrong `reg...` offset macro can produce valid C that accesses an unrelated register.
- Several fields are operationally sensitive: reset command/status bits, link speed/width control, link management masks, error-injection fields, and PRBS controls should not be toggled casually in normal driver paths.
- Mask constants use `L` suffixes and include high-bit values such as `0x80000000L`. Callers should keep these in unsigned 32-bit contexts to avoid signedness surprises in comparisons or shifts.
- Many fields are multi-bit enumerations, but this header only gives bit positions and masks. Valid enum values, write-one-to-clear behavior, sticky status semantics, and reset defaults must come from hardware documentation or generated register specs, not from this chunk alone.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of `BIFP4_0_PCIE_RX_CREDITS_ALLOCATED_P` and the previous `BIFP4_0_PCIE_RX_CNTL3` group.
- The following chunk contains the rest of `BIF0_SWRST_COMMAND_1`, then `BIF0_SWRST_CONTROL_*`, endpoint reset controls, `BIF0_CPM_CONTROL`, and additional clock/power fields that are used with some `BIF0` fields in driver code.
- Address definitions for every register in this chunk are in `nbio_7_7_0_offset.h`, not this file. Any merged report should pair shift/mask groups with those offsets and the `BASE_IDX` values.
- Runtime semantics for fields such as LTSSM states, equalization controls, PRBS modes, strap meanings, and reset sequencing are not encoded here. They require hardware register documentation or inspection of all driver call sites.
