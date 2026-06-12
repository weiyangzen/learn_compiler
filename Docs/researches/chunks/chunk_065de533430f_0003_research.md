# Chunk Research: chunk_065de533430f_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_1_sh_mask.h`
Line range: 10160-14416

## Scope And Purpose

This chunk is the tail of the generated AMD GMC 7.1 shift/mask header. It exports preprocessor constants that describe bitfield masks and shifts for memory-controller, memory-I/O debug, sequencer, data-loopback, and arbitration registers. There are no C functions, structs, enums, executable statements, local variables, or direct include statements in this range.

The visible API surface is entirely macro based:

- `<REGISTER>__<FIELD>_MASK` defines the bit mask for a hardware register field.
- `<REGISTER>__<FIELD>__SHIFT` defines the bit offset for the same field.
- Most `MC_IO_DEBUG_*` registers in this chunk use four byte-wide fields, `VALUE0` through `VALUE3`, with masks `0xff`, `0xff00`, `0xff0000`, and `0xff000000` and shifts `0x0`, `0x8`, `0x10`, and `0x18`.

The chunk contains 4255 `#define` lines. Line 10160 starts in the middle of `MC_IO_DEBUG_UP_37`, so that register's earlier `VALUE*` definitions are outside this chunk. Line 14416 closes the header guard with `#endif /* GMC_7_1_SH_MASK_H */`.

## Register Family Map

- Lines 10160-11136: tail of the indexed `MC_IO_DEBUG_UP_*` family, from the final `VALUE3__SHIFT` for `MC_IO_DEBUG_UP_37` through complete `MC_IO_DEBUG_UP_38` to `MC_IO_DEBUG_UP_159` byte-lane mask/shift definitions.
- Lines 11137-13904: `MC_IO_DEBUG_*` register fields for memory PHY/debug lanes and signals. Families cover `DQB0L/H` through `DQB3L/H`, `DBI`, `EDC`, `WCK`, `CK`, `ADDRL/H`, `ACMD`, `CMD`, `WCDR`, and related controls such as `MISC`, `CLKSEL`, `OFSCAL`, `RXPHASE`, `TXPHASE`, `RX_VREF_CAL`, `TXSLF`, `TXBST_PD`, `TXBST_PU`, `RX_EQ`, `CDR_PHSIZE`, `RX_EQ_PM`, and `RX_DYN_PM` for `D0` and `D1` where applicable.
- Lines 13905-14078: `MC_SEQ_*` sequencer fields for pipe delay, clock-gating/programming force controls, G5 power-down/wakeup command/control, sequencer sideband register read/status, PHY register broadcast masks, power-management dynamic-voltage-scaling commands, and DLL standby timing. Many registers have normal and `_LP` low-power variants with matching fields.
- Lines 14079-14206: `MC_DLB_*` data-loopback, PRBS, FIFO, sweep, configuration, write-mask, and status fields. These include enable/reset bits, PRBS run/error controls, checker/generator selection, channel configuration, FIFO pointer/strobe controls, sticky error bits, lock/sweep-done status, and eight full-width miscellaneous status registers.
- Lines 14207-14414: `MC_ARB_HARSH_*` memory-arbiter harsh-priority fields for read and write paths. These include enable masks for transaction/bandwidth/fixed/starve priorities, high/low threshold groups, bandwidth period/count groups, saturation groups, and final read/write control fields such as forced highest priority, round-robin, bank-age-only, legacy mode, catch-up, stall mode, forced stalls, and performance monitor selection.
- Line 14416: header guard close.

## API Surface

These macros are consumed by low-level AMDGPU register programming code that reads, writes, or updates individual fields in GMC 7.1 registers. They are normally paired with offset/address headers that name the register address, while this file names only the field positions inside each register.

Important exported macro groups:

- `MC_IO_DEBUG_UP_<n>__VALUE[0-3]_*`: generic 8-bit debug payload fields for indexed UP debug registers.
- `MC_IO_DEBUG_<lane/control>_<D0|D1>__VALUE[0-3]_*`: byte-lane encodings for PHY debug controls across data byte lanes, DBI, EDC, clocks, address/command lanes, WCK/WCDR, equalization, VREF, phase, offset calibration, and dynamic power-management controls.
- `MC_SEQ_CNTL_3__*`: pipe delay and force/control bits, including `REPCG_EN_D0/D1`, `FCK_FRC`, `DBI_FRC`, `PRGRM_CDC`, `DQS_FRC`, `DQS_FRC_PAT`, `IDSC_EN`, and `CAC_EN`.
- `MC_SEQ_G5PDX_*`: GDDR5 power-down exit/control fields and full 32-bit command payload registers, with `_LP` mirrors.
- `MC_SEQ_SREG_*` and `MC_SEQ_PHYREG_BCAST__*`: sideband register read/status and broadcast channel/mask selection.
- `MC_SEQ_PMG_DVS_*` and `MC_SEQ_DLL_STBY*`: power-management DVS command fields and DLL standby enable/timing controls.
- `MC_DLB_*`: data-loopback and PRBS control/status fields, including whole-register `DATA` and error-limit fields.
- `MC_ARB_HARSH_*`: read/write arbiter priority, bandwidth, saturation, threshold, and control fields split across group 0-3 and group 4-7 registers.

## Control Flow

There is no runtime control flow. The only ordering is declarative and generated:

1. Register field masks and shifts appear in adjacent pairs for each field.
2. Repeated debug registers pack four 8-bit `VALUE` fields into one 32-bit register.
3. Many families are mirrored across channel/data-slice suffixes (`D0`, `D1`) or read/write suffixes (`_RD`, `_WR`).
4. The file ends with the surrounding include guard close.

The chunk boundary interrupts declarative state: the first visible line is only `MC_IO_DEBUG_UP_37__VALUE3__SHIFT`, whose matching mask and earlier values are before line 10160.

## State And Data Model

This header stores no mutable software state. It models hardware register layout as compile-time constants. The represented hardware state includes:

- Memory-I/O debug state for indexed debug registers and lane-specific PHY controls.
- Per-channel or per-data-slice tuning state for clocks, phase, transmit boost pull-up/pull-down, self settings, equalization, offset calibration, VREF calibration, CDR phase sizing, and dynamic power modes.
- Memory sequencer state for pipe timing, clock-gating/force controls, sideband register access, broadcast selection, G5 power-down exit sequencing, DVS commands, and DLL standby timing.
- Data-loopback state for PRBS generation/checking, FIFO reset/synchronization, sweep timing, channel masks, status collection, and sticky error reporting.
- Memory-arbiter harsh-priority state for traffic-class enablement, per-group high/low/bandwidth/saturation parameters, and read/write harsh-control behavior.

Because masks and shifts are the public contract, callers must keep each `*_MASK` with its matching `*__SHIFT`. A wrong pair can silently encode or decode the wrong bitfield while still compiling cleanly.

## Dependencies And Integration Points

Direct dependencies are limited to the C preprocessor and the header guard that was opened earlier in the file. Practical dependencies are external:

- Register offset headers identify the MMIO address corresponding to each register name; this chunk only describes fields.
- AMDGPU register helper macros/functions use these masks and shifts to construct read-modify-write values.
- Hardware initialization, memory training, power-management, diagnostics, and arbitration code may depend on exact bit positions matching the GMC 7.1 register database.
- Generated tooling must preserve naming patterns such as `MASK_MASK` fields (`MC_DLB_SETUPFIFO__SYNC_RST_MASK_MASK`, `MC_SEQ_PHYREG_BCAST__DQ_MASK_MASK`) because the doubled `MASK` is part of the generated field name, not a typo.

## Risks

- Boundary truncation: `MC_IO_DEBUG_UP_37` is incomplete in this chunk, so a merged report must combine preceding lines for a complete field list.
- Generated-header drift: these constants are likely generated from hardware descriptions; hand edits or regeneration from the wrong ASIC database would compile but misprogram registers.
- Repeated byte-lane pattern risk: most debug registers share identical four-byte field layouts, making copy/paste, script, or table-generation off-by-one errors hard to spot by inspection.
- Mirrored-family mismatch: `_D0`/`_D1`, `_LP`, `_RD`/`_WR`, and group 0-3 versus group 4-7 definitions are structurally similar but target different hardware state.
- Field-name ambiguity: generated names ending in `MASK_MASK` are legitimate fields whose names contain `MASK`; simplistic parsers may collapse or rename them incorrectly.
- Full-width masks: definitions such as `*_DATA_MASK 0xffffffff` or `PRBS_ERR_CNT_LIMIT_MASK 0xffffffff` must be treated as 32-bit fields, not absent subfields.
- Include-guard close: line 14416 belongs to the whole header, so chunk-local consumers should not infer that the entire file starts in this chunk.

## Unresolved Cross-Chunk References

- The complete `MC_IO_DEBUG_UP_37` definition is before line 10160.
- Earlier chunks define the header guard opening and preceding GMC 7.1 register-field families; this chunk only contains the tail of the file.
- Matching register offset definitions are not in this `*_sh_mask.h` chunk and are needed to identify actual MMIO addresses.
- Call sites that interpret these fields, including memory training, DLB/PRBS diagnostics, DVS sequencing, and arbiter configuration, are outside this generated header.
