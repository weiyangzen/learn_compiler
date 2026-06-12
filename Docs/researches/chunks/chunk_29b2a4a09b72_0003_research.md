# Chunk Research: chunk_29b2a4a09b72_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_1_sh_mask.h`
Line range: 9961-14961

## Scope

This chunk covers the middle of the generated-style AMDGPU GMC 8.1 register bitfield mask header. The visible range contains 5001 preprocessor `#define` lines: 2501 `*_MASK` definitions and 2500 `*__SHIFT` definitions. There are no C types, functions, storage objects, includes, or conditional blocks in this slice.

The chunk is not aligned to semantic register boundaries. It begins inside `MC_SEQ_WR_CTL_2_LP`, after the D0 data/DQS high-delay fields at lines 9957-9960, and ends inside `MC_SEQ_DLL_STBY`, before the matching shift for `MSTRSTBY_VAL` and the remaining standby-delay fields at lines 14962 and later.

The dominant content is memory-controller sequencer, memory PLL, training state-machine, power-management, and IO debug bitfield data. These macros are intended to be combined with the paired register-address macros from `gmc_8_1_d.h`, for example `mmMPLL_CNTL_MODE`, `mmMC_SEQ_PMG_DVS_CMD`, `mmMC_SEQ_IO_DEBUG_INDEX`, and `ixMC_IO_DEBUG_UP_159`.

## APIs And Data Defined

This header exposes compile-time bitfield APIs. For each hardware register field, the header normally provides:

- `<REGISTER>__<FIELD>_MASK`: the raw bit mask to isolate or update the field in a 32-bit MMIO register value.
- `<REGISTER>__<FIELD>__SHIFT`: the low-bit position used to shift an unmasked value into or out of the field.

The visible register families are:

- Lines 9961-9970: trailing `MC_SEQ_WR_CTL_2_LP` low-power write-control fields for D0/D1 high-delay and `WCDR_EN`. The first two fields of this register are in the previous chunk.
- Lines 9971-10040: low-power memory power-management command/timing registers: `MC_SEQ_PMG_CMD_EMRS_LP`, `MC_SEQ_PMG_CMD_MRS_LP`, `MC_SEQ_PMG_CMD_MRS1_LP`, `MC_SEQ_PMG_CMD_MRS2_LP`, and `MC_SEQ_PMG_TIMING_LP`. These define DRAM command address, mode operation, bank, end, chip-select, high address bits, and CKE/self-refresh timing fields.
- Lines 10041-10060: IO readback registers `MC_SEQ_IO_RWORD0` through `MC_SEQ_IO_RWORD7`, `MC_SEQ_IO_RDBI`, and `MC_SEQ_IO_REDC`, each represented as full-width 32-bit data/mask/EDC fields.
- Lines 10061-10200: sequencer training and test state machine control. `MC_SEQ_TCG_CNTL` controls reset, channel enable, start, FIFO load, command issue, refresh behavior, DBI, and done status. `MC_SEQ_TSM_CTRL` and related `MC_SEQ_TSM_*` registers describe state-machine actions, tests, counters, flags, update behavior, EDC/DBI/WCDR capture words, and miscellaneous WCDR/channel offsets.
- Lines 10201-10208: sequencer timer and DRAM error insertion fields.
- Lines 10209-10272: PHY timing fields for D0/D1 plus `MC_PHY_TIMING_2`, including RX/TX clock delay/extension/inversion/force controls, clock enables, write delay, and forced receive data power-on bits.
- Lines 10273-10566: memory PLL and MCLK control/status fields. This includes `MC_SEQ_MPLL_OVERRIDE`, `MCLK_PWRMGT_CNTL`, `DLL_CNTL`, microcode registers `MPLL_SEQ_UCODE_1/2`, `MPLL_CNTL_MODE`, function controls, spread-spectrum registers, `MPLL_CONTROL`, and AD/DQ PLL status registers.
- Lines 10567-10656: power-gating hardware/software control for the memory sequencer: `MC_SEQ_PMG_PG_HWCNTL`, `MC_SEQ_PMG_PG_SWCNTL_0`, and `MC_SEQ_PMG_PG_SWCNTL_1`.
- Lines 10657-10766: sequencer TSM debug index/data and decoded debug counters/status words: `MC_TSM_DEBUG_*`.
- Lines 10677-12050: indexed IO debug window fields. `MC_SEQ_IO_DEBUG_INDEX` and `MC_SEQ_IO_DEBUG_DATA` provide the access window, while `MC_IO_DEBUG_UP_0` through `MC_IO_DEBUG_UP_159` define four 8-bit `VALUE0`-`VALUE3` lanes per indexed debug register.
- Lines 12051-14818: extensive per-lane/per-channel IO debug field groups. These cover DQB0-DQB3 low/high byte lanes, DBI, EDC, WCK, CK, ADDRL, ADDRH, ACMD, CMD, DQ0/DQ1, and WCDR debug views. The repeated field shape is usually four byte-wide `VALUE0`-`VALUE3` masks/shifts over bits 0-31.
- Lines 14819-14846: `MC_SEQ_CNTL_3` pipe delay, replay clock-gating, force-pattern, IDSC, and CAC fields.
- Lines 14847-14886: GDDR5 power-down/exit controls and command words: `MC_SEQ_G5PDX_CTRL`, `MC_SEQ_G5PDX_CTRL_LP`, `MC_SEQ_G5PDX_CMD0`, `MC_SEQ_G5PDX_CMD0_LP`, `MC_SEQ_G5PDX_CMD1`, and `MC_SEQ_G5PDX_CMD1_LP`.
- Lines 14887-14916: sequencer sideband/special-register read/status and PHY-register broadcast controls. `MC_SEQ_PHYREG_BCAST` exposes channel enables plus lane-class mask bits for CKE, DQ, DBI, EDC, WCK, WCDR, CLK, CMD, and ADR.
- Lines 14917-14952: dynamic-voltage-scaling controls and command words: `MC_SEQ_PMG_DVS_CTL`, `MC_SEQ_PMG_DVS_CTL_LP`, `MC_SEQ_PMG_DVS_CMD`, and `MC_SEQ_PMG_DVS_CMD_LP`.
- Lines 14953-14961: the opening fields of `MC_SEQ_DLL_STBY`: enable, VCTRL ADC force/value, master-standby force, and the mask for master-standby value. The shift and remaining delay fields continue after the chunk.

## Control Flow

There is no executable control flow in this chunk. The preprocessor also has no local branching here; it is a flat sequence of macro definitions inside the file-level include guard that starts before this range.

Runtime control flow is indirect. Driver code reads a 32-bit register, applies a visible `*_MASK` and `*__SHIFT`, then writes the modified value through AMDGPU register helpers or command tables. The chunk itself does not encode access permissions, ordering constraints, polling rules, or reset sequencing.

Visible examples from this tree show how these macros participate in runtime paths:

- BACO/power-management command tables in `ci_baco.c`, `tonga_baco.c`, and `polaris_baco.c` use `MPLL_CNTL_MODE__MPLL_SW_DIR_CONTROL_MASK`, `MPLL_CNTL_MODE__MPLL_MCLK_SEL_MASK`, and `MPLL_CNTL_MODE__GLOBAL_MPLL_RESET_MASK` with their shifts to switch or reset the memory PLL.
- SMU manager code maps normal sequencer registers to low-power variants such as `mmMC_SEQ_PMG_DVS_CMD_LP`, `mmMC_SEQ_PMG_DVS_CTL_LP`, `mmMC_SEQ_G5PDX_CMD0_LP`, and `mmMC_SEQ_DLL_STBY_LP`; the masks in this chunk define field layout for those copied values.
- `gmc_v8_0.c` writes `mmMC_SEQ_IO_DEBUG_INDEX` with `ixMC_IO_DEBUG_UP_159` and reads `mmMC_SEQ_IO_DEBUG_DATA`; this chunk defines the indexed debug data field layout for `MC_IO_DEBUG_UP_159`.

## State And Data Effects

The chunk declares no storage and mutates no state by itself. Its state impact comes from consumers using the constants to access hardware registers.

The represented hardware state includes:

- DRAM sequencer low-power command programming for mode-register commands, EMRS/MRS command fields, power-management timing, DVS command/control, and G5 power-down/exit command words.
- Training/test state machine state for TCG/TSM start, done/error bits, debug counters, action/test encodings, EDC/DBI/WCDR captures, and debug index/data windows.
- PHY and IO training/debug state for clock/data delay, clock enable, RX/TX phase, offset calibration, VREF calibration, equalization, dynamic power management, TX boost pull-up/pull-down, WCDR phase/clock/select/capture, and per-channel debug bytes.
- Memory PLL and clocking state for MCLK power management, DLL timing/ready/reset, MPLL microcode, MPLL mode/function/spread-spectrum/control, and per-PLL status.
- Broadcast and sideband register access state through `MC_SEQ_PHYREG_BCAST`, `MC_SEQ_SREG_READ`, and `MC_SEQ_SREG_STATUS`.

Because these are masks and shifts, the invariant is that a consumer must mask before shifting on reads and shift before masking/ORing on writes. Full-width fields with mask `0xffffffff` and shift `0x0` represent whole-register payloads; byte-lane debug fields typically partition the register into four 8-bit values.

## Dependencies

- The paired address header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_1_d.h`. It supplies `mm...` and `ix...` register identifiers, while this file supplies bitfield layout.
- Direct include sites for `gmc_8_1_sh_mask.h` include AMDGPU GMC/display/KFD paths and powerplay SMU/HWMGR paths, including `amdgpu/gmc_v8_0.c`, `amdgpu/vi.c`, `amdgpu/dce_v10_0.c`, `amdgpu/sdma_v3_0.c`, `amdgpu/amdgpu_amdkfd_gfx_v8.c`, `display/dc/dce112/dce112_compressor.c`, and several `pm/powerplay` BACO/SMU files.
- Runtime register access depends on AMDGPU/cgs helpers and command-table interpreters such as `RREG32`, `WREG32`, `cgs_read_register`, `cgs_write_register`, and BACO `CMD_READMODIFYWRITE` entries.
- Cross-ASIC consistency matters. Adjacent generations such as `gmc_7_1_sh_mask.h` define many of the same register/field names, sometimes with changed field availability or literal formatting. Shared power-management code relies on matching macro names for the selected ASIC header.
- Hardware meaning is external to this chunk. The header provides numeric bit layout but not the legal value ranges beyond bit width, side effects, reset values, read/write permissions, or sequencing requirements.

## Risks And Invariants

- This is hardware ABI data. A wrong mask or shift can target the wrong field inside a memory-controller register, causing incorrect DRAM training, PLL switching, power-state transitions, or debug reads.
- The file is a global macro namespace. Including multiple incompatible GMC generation mask headers in one compilation unit can collide on common names such as `MPLL_CNTL_MODE__MPLL_SW_DIR_CONTROL_MASK`.
- Several definitions intentionally use repeated names with `MASK_MASK`, such as `MC_SEQ_TCG_CNTL__VPTR_MASK_MASK` and `MC_SEQ_PHYREG_BCAST__DQ_MASK_MASK`. These are not typos in this chunk; the field name itself ends in `MASK`, and the generator appends `_MASK` for the macro kind.
- The indexed IO debug region is highly regular. `MC_IO_DEBUG_UP_0` through `MC_IO_DEBUG_UP_159` and most lane debug groups use four byte fields at shifts 0, 8, 16, and 24. Any skipped index or changed shift would silently decode debug data incorrectly.
- Many low-power registers mirror normal-power registers by name with `_LP`. SMU manager code copies normal registers to low-power registers. Divergence between corresponding normal and `_LP` field layouts must be deliberate.
- Some fields are status bits, some are write controls, and some are full 32-bit payloads. This header does not distinguish read-only, write-one-to-clear, self-clearing, or command-trigger fields.
- The chunk boundaries split two registers. A naive per-chunk consumer would see `MC_SEQ_WR_CTL_2_LP` missing its D0 data/DQS first fields and `MC_SEQ_DLL_STBY` missing the `MSTRSTBY_VAL__SHIFT` and remaining standby timing fields.
- Manual reformatting has compile-time risk even if numeric values do not change, because downstream code references exact macro names.

## Unresolved Cross-Chunk References

- `MC_SEQ_WR_CTL_2_LP` starts before this range. Lines 9957-9960 define `DAT_DLY_H_D0` and `DQS_DLY_H_D0`, which are needed to describe the complete register.
- `MC_SEQ_DLL_STBY` continues after this range. Line 14962 supplies `MC_SEQ_DLL_STBY__MSTRSTBY_VAL__SHIFT`, and later lines define entry/standby/CKE/exit delay fields plus the `_LP` variant.
- The file-level license, include guard start, earlier memory-controller field families, and final `#endif` are outside this chunk.
- Address constants for every visible register are unresolved here and must be merged from `gmc_8_1_d.h` or adjacent research for that file.
- Runtime behavior for training, PLL switching, BACO, DVS, and debug probing is only visible through external consumers. This chunk documents the bitfield vocabulary but not the full procedures that use it.
