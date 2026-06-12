# Chunk Research: chunk_c684b6cff9de_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`
Line range: 19902-22340

## Scope

This chunk is the tail of the generated NBIO 6.1 default-value header. It contains only preprocessor `#define` constants and generated `// addressBlock:` comments, followed by the file's closing `#endif` for `_nbio_6_1_DEFAULT_HEADER`.

The range starts in the middle of the DWC E12MP PHY X4 namespace for `smnDWC_E12MP_PHY_X4_NS_X4_3_*`. It then completes several PHY default families, defines LCU KPFIFO/KPNP defaults, enumerates per-VF NBIF/BIF defaults for VF0 through VF15, and ends with Syshub indirect MMREG defaults. There are no C functions, structs, enums, inline helpers, assignments, loops, or runtime branches in this range.

## APIs And Data Defined

The chunk exports 2,332 compile-time default-value macros:

- `smnDWC_E12MP_PHY_X4_NS_X4_3_*_DEFAULT` macros dominate the chunk. They cover the remainder of `RAWLANE1`, complete `RAWLANE2` and `RAWLANE3`, generic `RAWLANEX`, `LANEX`, `SUPX`, and a large `RAWCMNX_DIG_MEM_*` table. These constants describe default PHY digital/analog, PCS/PMA, AON, FSM, IRQ, TX/RX control, calibration, PLL, retune, and microcode/memory table values.
- `smnKPFIFO3_*_DEFAULT` macros under `nbio_lcu_kpfifo_kpfifo3_kpfifo_dir` define six default values for primary TX FIFO HSCID, lane 0-3 FIFO controls, and PCS/PMA soft reset.
- `smnKPNP_SNPS3_*_DEFAULT` and `smnKPNP_SNPS3_REG_RST_CTRL_DEFAULT` macros under `nbio_lcu_kpnp_kpnp3_kpnp_dir` define eleven KPNP PHY information, lane request, PMA control, and reset defaults.
- `mmBIF_BX_DEV0_EPF0_VF{0..15}_*_DEFAULT` macros define a repeated default contract for all 16 virtual functions of device 0 endpoint function 0. Each VF has a `SYSPFVFDEC` group with `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI`, plus a `BIFPFVFDEC1` group with BME/atomic status, doorbell self-ring GPA aperture, HDP coherency flush, GPU HDP flush request/done, transaction pending, transmit/receive mailbox buffer dwords, mailbox control/interrupt control, and `BIF_VMHV_MAILBOX`.
- `ixSYSHUB_MMREG_IND_*_DEFAULT` macros under `syshub_mmreg_ind_syshubind` define Syshub clock-gating, dynamic shutdown, QoS, client-control, idle/timer/scratch/mask, DMA/HST clock-domain, and NIC400 fabric defaults.

Most default values are zero. Notable non-zero defaults in this chunk include:

- DWC PHY lane/PCS/PMA/control values such as `PCS_XF_TX_OVRD_IN` `0x0000005b`, `PCS_XF_TX_OVRD_IN_1` `0x00000f07`, `PCS_XF_RX_OVRD_IN` `0x0000008c`, `PMA_XF_LANE_OVRD_IN/OUT` `0x00000003`, `TX_CTL_TX_FSM_CTL` `0x000000de`, `RX_CTL_RX_LOS_MASK_CTL` `0x00000107`, and `RX_CTL_RX_DATA_EN_OVRD_CTL` `0x00007d09`.
- AON analog offset defaults, frequently `0x00000080`, RX IQ/slicer controls `0x00000007`, DFE tap defaults `0x00000800`, and IRQ reset-return request defaults `0x00000001`.
- KPNP PMA/reset defaults: `PMA_CONTROL1` `0x000000b1`, `PMA_CONTROL2` `0x00000004`, `LANE_SOFT_RESET` `0x000000ff`, and `REG_RST_CTRL` `0x00000001`.
- Per-VF `DOORBELL_SELFRING_GPA_APER_CNTL_DEFAULT` is consistently `0x00000100`; most other VF defaults are zero.
- Syshub defaults such as `DMA_CLK*_SW*_SYSHUB_QOS_CNTL` `0x0000001e`, DMA client controls `0x20200000`, `SYSHUB_CG_CNTL` `0x00082000`, `SYSHUB_HP_TIMER` and `DS_CTRL2_*` `0x00000100`, `SYSHUB_MGCG_CTRL_*` `0x00000080`, and `SYSHUB_SCRATCH` `0x00000040`.

These macros are values only. Offsets, masks, shifts, and SMN addressing live in sibling generated headers such as `nbio_6_1_offset.h`, `nbio_6_1_sh_mask.h`, and `nbio_6_1_smn.h`.

## Control Flow

There is no runtime control flow. The only preprocessor control-flow element visible in this chunk is the closing `#endif` at the end of the file.

The practical consumer flow is indirect:

1. AMDGPU or PowerPlay code includes `nbio_6_1_default.h`, usually alongside offset and mask headers.
2. Consumers select a `_DEFAULT` macro when they need a generated reset/default value for NBIO 6.1 hardware.
3. Runtime register access code combines those values with register offsets, masks, and hardware access paths defined outside this chunk.

The repeated VF groups imply no loop in the header itself. Any loops over VF indices, PHY lanes, mailbox dwords, or Syshub clients must be implemented by consuming code or generated tables elsewhere.

## State And Data Effects

This chunk has no mutable C state and performs no reads or writes. It affects compilation by adding macro names to the translation unit's preprocessor namespace.

The hardware state represented by the constants includes:

- PCIe/SerDes PHY state for DWC E12MP raw lanes and generic lane/common blocks, including reset, power, calibration, TX/RX adaptation, PCS/PMA override, interrupt, PLL, and internal memory-table defaults.
- LCU FIFO and KPNP PHY reset/control defaults.
- SR-IOV/virtual-function-facing BIF state for VF0-VF15, including MM index/data windows, doorbell GPA aperture control, HDP flush tracking, transaction pending, and PF/VF mailbox buffers.
- Syshub fabric, clock-domain, QoS, client-control, clock-gating, idle/timer, and NIC400 defaults.

Changing these constants would not directly mutate hardware at include time, but it can change later driver writes or comparisons if consumers use the generated defaults for initialization, reset validation, debugging, or register table construction.

## Dependencies

- The include guard `_nbio_6_1_DEFAULT_HEADER` is opened earlier in the same file and closed by this chunk.
- Direct include sites found in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c` and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`. The same consumers include or pair this file with `nbio_6_1_offset.h` and `nbio_6_1_sh_mask.h`.
- Additional NBIO 6.1 users, such as `mxgpu_ai.c`, `psp_v3_1.c`, and display resource code, include the offset and mask headers but not necessarily this default header directly.
- Macro name prefixes encode the access/address space expected by consumers: `smn*` for SMN-style NBIO/PHY symbols, `mm*` for MMIO register default symbols, and `ix*` for indexed Syshub MMREG defaults.
- The generated address-block comments are metadata for humans and tooling. The latter part of the chunk has explicit markers for KPFIFO, KPNP, each VF `SYSPFVFDEC`/`BIFPFVFDEC1` block, and Syshub; the DWC PHY part begins before a visible marker in this range.
- Direct `rg` checks for representative macros in this chunk found definitions in generated headers but no ordinary source use for the sampled DWC, KPNP, VF10 doorbell, or Syshub defaults. This suggests many entries are exported for generated completeness, table generation, diagnostics, or out-of-tree users rather than active in-tree C references.

## Risks And Invariants

- Numeric fidelity is the main invariant. These values are hardware reset/default contracts for a specific NBIO generation; changing one can silently misinitialize or misvalidate the wrong hardware behavior.
- Macro spelling is also API. Token-pasting, generated tables, or external users may rely on exact names such as `RAWLANEX`, `VF15`, `DOORBELL_SELFRING_GPA_APER_CNTL`, or `SYSHUB_MMREG_IND`.
- The line range starts mid-family. Lines before 19902 define earlier `RAWLANE1` defaults; reviewing this chunk alone does not provide the complete lane-1 default set.
- The DWC PHY block contains highly patterned but not semantically interchangeable data. Repetition across `RAWLANE2`, `RAWLANE3`, and `RAWLANEX` should not be mechanically normalized without checking the upstream hardware register database.
- The `RAWCMNX_DIG_MEM_CMN*` table contains dense opaque constants that likely encode PHY firmware/microsequencer or register-memory defaults. Their values should be treated as atomic generated data rather than inferred C logic.
- Per-VF blocks must remain aligned across VF0-VF15. A missing or shifted macro in one VF group could break generated lookup patterns even if ordinary C source does not reference it directly.
- The final `#endif` is structurally important. Removing or moving it would break the include guard and can cause compile failures or duplicate macro diagnostics.
- Manual edits risk divergence from AMD's generated register database and from related NBIO generation headers, including `nbio_2_3_default.h` and `nbio_7_0_default.h`, where some similarly named defaults also appear.

## Unresolved Cross-Chunk References

- Earlier chunks define the include guard opening, license, earlier NBIO 6.1 default families, and the beginning of `smnDWC_E12MP_PHY_X4_NS_X4_3_RAWLANE1_*`.
- The exact address-block marker for the DWC PHY family is outside this line range; this chunk starts after that marker and inside the lane-1 IRQ/PMA/TX/RX defaults.
- The offset, shift/mask, and SMN address definitions corresponding to these defaults are in sibling generated headers outside this chunk.
- Runtime code that decides when to program defaults, compare reset values, manage SR-IOV VF mailboxes, handle HDP flushes, or control Syshub clock/QoS state is outside this header.
- Any hardware documentation explaining opaque DWC `RAWCMNX_DIG_MEM_*` constants, PHY calibration values, and Syshub/NIC400 fabric semantics is not present in this chunk.
- There is no following content in this source file after the Syshub defaults and closing `#endif`; cross-chunk continuation only exists backward.
