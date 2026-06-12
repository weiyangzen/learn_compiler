# Chunk Research: chunk_e861e04d9955_0005

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF608.h`
Line range: 10834-13732

## Scope

This chunk is a generated BF608 hardware definition header segment. It contains C preprocessor constants only: register field positions (`BITP_*`), bit masks (`BITM_*`), enumerated field values (`ENUM_*`), and raw memory-mapped register addresses (`REG_*`). There are no functions, structs, storage definitions, inline helpers, or executable statements.

The range starts in the middle of the `SPI_SLVSEL` field definitions, continues through SPI interrupt/status fields, expands large register-address maps for DMA, ACM0, DMC0, SCB0-SCB11, L2CTL0, and SEC0, and ends inside the `SEC_CCTL` bitfield definition. Both file boundaries are therefore cross-chunk boundaries.

## APIs And Macro Surface

The exported API is the macro namespace consumed by C/assembly code and by `cdefBF608.h` pointer aliases.

SPI macro groups in this chunk:

- `SPI_SLVSEL` tail: `SSEL1..SSEL7` input masks/enums and `SSE1..SSE7` slave-select enable masks/enums. The `BITP_SPI_SLVSEL_*` position definitions are immediately before this chunk.
- `SPI_RWC`, `SPI_RWCR`, `SPI_TWC`, and `SPI_TWCR`: 16-bit receive/transmit word-count and reload masks at bit position 0.
- `SPI_IMSK`, `SPI_IMSK_CLR`, and `SPI_IMSK_SET`: interrupt mask, mask-clear, and mask-set bits for transmit/receive finish, transmit/receive start, mode fault, transmit collision, transmit underrun, receive overrun, and transmit/receive urgent watermark events.
- `SPI_STAT`: status bits for FIFO full/empty, flow-control stall, FIFO fill levels, transfer start/finish, error conditions, urgent watermarks, and single-word completion.
- `SPI_ILAT` and `SPI_ILAT_CLR`: interrupt latch and latch-clear bits for the same event set as `SPI_IMSK`.

Register-address macro groups:

- `REG_DMA0_*` through `REG_DMA46_*`: 47 DMA channel blocks. Each channel exposes descriptor-next, start address, configuration, X/Y count and modifier, current/previous descriptor, current address, status, current counts, bandwidth-limit count/current, and bandwidth-monitor count/current. Channel blocks are regular in layout but not contiguous in one simple base range: early channels begin near `0xFFC41000`, while later groups move into `0xFFC10000`, `0xFFC12000`, and `0xFFC14000` ranges.
- `REG_ACM0_*`: ACM0 control, timing, status, event status/mask, missed-event status/mask, 16 event-control registers, 16 event-time registers, 16 event-order registers, and two timer registers.
- `REG_DMC0_*`: DDR memory controller control/status, efficiency, priority, priority mask, configuration, timing registers, mode-register shadow/masks, DLL/PHY controls, and pad control.
- `REG_SCB0_*` through `REG_SCB11_*`: system crossbar read/write arbitration slots plus slave/master interface count registers. SCB0 has six arbitration slots, SCB10 has three, SCB11 has seven, and SCB1-SCB9 expose one read and one write slot each in this range.
- `REG_L2CTL0_*`: L2 memory controller control, core/system access control, status, priority counters, refresh address, eight ECC error-address registers, and two error type/address pairs.
- `REG_SEC0_*`: SEC core interface registers for two cores, fault-management registers, global registers, and 140 source-control plus 140 source-status registers.

Reusable bitfield layout groups after the address maps:

- `DMA_CFG`, `DMA_DSCPTR_PRV`, `DMA_STAT`, `DMA_BWLCNT`, and `DMA_BWLCNT_CUR`.
- `ACM_CTL`, `ACM_TC0`, `ACM_TC1`, `ACM_STAT`, `ACM_EVSTAT`, `ACM_EVMSK`, `ACM_MEVSTAT`, `ACM_MEVMSK`, `ACM_EVCTL`, and `ACM_EVORD`.
- `DMC_CTL`, `DMC_STAT`, `DMC_EFFCTL`, `DMC_PRIO`, `DMC_PRIOMSK`, `DMC_CFG`, `DMC_TR0`, `DMC_TR1`, `DMC_TR2`, `DMC_MSK`, `DMC_MR`, `DMC_EMR1`, `DMC_EMR2`, `DMC_DLLCTL`, `DMC_PHY_CTL1`, `DMC_PHY_CTL3`, and `DMC_PADCTL`.
- `SCB_ARBR`, `SCB_ARBW`, `SCB_SLAVES`, and `SCB_MASTERS`.
- `L2CTL_CTL`, `L2CTL_ACTL_C0`, `L2CTL_ACTL_C1`, `L2CTL_ACTL_SYS`, `L2CTL_STAT`, `L2CTL_RPCR`, `L2CTL_WPCR`, `L2CTL_RFA`, `L2CTL_ET0`, and `L2CTL_ET1`.
- `SEC_CCTL` starts at the end of the chunk and is incomplete here.

All masks are expressed through `_ADI_MSK(hex,uint32_t)`, so the macro surface depends on that helper preserving the intended unsigned 32-bit mask type.

## Control Flow

There is no runtime control flow in this chunk. The C preprocessor substitutes constants, and downstream code supplies all reads and writes.

The implied hardware control flows are encoded as register protocols:

- SPI software configures interrupt masks through `SPI_IMSK` or the set/clear aliases, polls or handles status in `SPI_STAT`, reads latches from `SPI_ILAT`, and clears latches through `SPI_ILAT_CLR`.
- DMA software programs descriptor pointers, start addresses, X/Y loop geometry, transfer sizes, trigger/interrupt behavior, and flow mode through each channel's `REG_DMA<n>_*` registers and the common `DMA_CFG` masks. Runtime progress is then visible in current descriptor/address/count registers and `DMA_STAT`.
- ACM0 event flow is timer/trigger driven. `ACM_CTL` selects timer enables, trigger sources/polarity, order reset behavior, and clock/chip-select polarity; event status, mask, missed-event, event-control, event-time, and event-order registers expose the event sequencer state.
- DMC0 flow is initialization and power-state oriented: `DMC_CTL` requests initialization, self-refresh, powerdown, deep powerdown, precharge, postpone refresh, and DLL calibration; `DMC_STAT` acknowledges idle, memory init done, refresh pending, power states, and DLL calibration completion.
- SCB registers encode arbitration programming: `ARBR`/`ARBW` select slot and slave interface for read/write master arbitration, and `SLAVES`/`MASTERS` report interface counts.
- L2CTL control/access/status registers encode lockable ECC mapping, write-disable state per bank and requester, ECC/error status, refresh address, and error classification.
- SEC0 address definitions expose the controller's core, fault, global, and source interfaces. The partial `SEC_CCTL` layout begins defining lock, NMI enable, wait-for-idle, reset, and enable controls.

Because this chunk only defines constants, ordering, locking, read-modify-write discipline, and memory barriers are the responsibility of callers.

## State And Side Effects

The header itself stores no C state, but nearly every macro names mutable memory-mapped hardware state.

SPI state visible here includes slave-select line state/enables, receive/transmit word counters, interrupt masks, interrupt latches, FIFO status levels, transfer-start/finish indications, mode fault, transmit collision, underrun/overrun, urgent watermark, flow-control stall, and completion state.

DMA state includes descriptor chain position, starting/current buffer addresses, X/Y transfer geometry, 1D/2D mode, current counts, channel run state, trigger wait state, FIFO fill, bus widths, error cause, peripheral IRQ, work-unit completion IRQ, and bandwidth limit/monitor counters.

ACM state includes global enable, timer enable, trigger selection/polarity, order reset, ADC/control timing, busy/current-event state, timer event completion, event completion flags, event interrupt masks, missed-event flags/masks, per-event enable/parameter fields, event order, and event timestamps.

DMC state includes DDR initialization, refresh, powerdown/self-refresh/deep-powerdown request and acknowledgement, DLL calibration, timing parameters, SDRAM sizing/width, mode-register shadows, PHY read phase, ODT, drive-strength/pad settings, and priority controls.

SCB state controls and reports system interconnect arbitration. L2CTL state controls ECC mapping, write access by bank for core0/core1/system, ECC error status per bank, refresh address, priority counters, and error IDs/types.

SEC0 state includes per-core control/status, pending/active/mask/priority/source-id registers, fault status/source/delay/COP-period registers, global control/status/raise/end registers, and per-source control/status for sources `0..139`.

Many status bits are likely read-sensitive or write-one-to-clear according to hardware documentation. This chunk explicitly marks ACM event and missed-event status bits as W1C, and the SPI/DMA/SEC naming includes clear/set/control registers that imply side effects on write.

## Dependencies

Direct dependencies visible in this chunk:

- `_ADI_MSK` must be defined earlier in `defBF608.h` or included context. Every `BITM_*` and `ENUM_*` macro in the chunk uses it.
- `uint32_t` must be available from `<stdint.h>` or prior include context before `_ADI_MSK(...,uint32_t)` is expanded.
- The file-level include guard, provenance comments, and any compiler pragmas are outside this line range.
- `cdefBF608.h` and downstream low-level code depend on the `REG_*` address macros here to construct typed volatile pointer aliases such as `pREG_DMA<n>_CFG`, `pREG_DMC0_CTL`, or `pREG_SEC0_SCTL<n>`.
- Hardware reference material is required for reset values, access permissions, ordering requirements, reserved bits, and exact write side effects. This chunk supplies names, positions, masks, selected enumerated values, and raw addresses only.

Cross-family dependencies implied by register protocols:

- `SPI_IMSK_CLR`, `SPI_IMSK_SET`, and `SPI_ILAT_CLR` reuse the same event bit positions as `SPI_IMSK`/`SPI_ILAT`; comments explicitly direct readers to common `ENUM_SPI_*` definitions near `SPI_IMSK`.
- All DMA channel register addresses share the common `DMA_*` bitfield layouts later in the chunk; the address map and field-layout definitions must be kept consistent.
- `ACM_EVSTAT`/`ACM_EVMSK` and `ACM_MEVSTAT`/`ACM_MEVMSK` use parallel event bit numbering, with status bits producing interrupts when corresponding mask bits are set.
- DMC mode/timing/shadow fields interact with external memory type and PHY settings; invalid combinations are not prevented by macros.
- SEC0 source register address arrays (`SCTL0..139` and `SSTAT0..139`) depend on a consistent source-ID numbering scheme defined outside this chunk.

## Risks And Edge Cases

- The chunk starts mid-register and ends mid-register. A per-file report must merge this with adjacent chunks to avoid presenting incomplete `SPI_SLVSEL` and `SEC_CCTL` APIs.
- Generated headers are fragile to manual edits. A single wrong mask, position, address, or missing numbered macro can silently direct firmware to the wrong hardware bit/register.
- `_ADI_MSK` hides type construction. If its definition changes, every mask and enum constant in this chunk changes type/value behavior.
- Several fields reserve only selected enum values despite wider masks, for example DMA `FLOW`, DMC sizing, DMC CAS latency, and DLL latency. Callers can still construct unsupported values manually.
- DMA channel addresses are not one contiguous arithmetic series across all 47 channels. Code that derives `REG_DMA<n>_*` addresses by a single base plus channel stride would fail around the address-range transitions.
- DMA descriptor and current-address registers carry hardware pointer values. Alignment requirements are only partially visible (`DMA_DSCPTR_PRV_DESCPPREV` starts at bit 2, implying low bits are not descriptor address bits).
- Register comments contain hardware semantics that may matter for side effects, such as W1C ACM status bits, SPI clear/set aliases, DMA illegal-write errors while running, and lock bits in L2CTL/SEC. Plain masks do not enforce those protocols.
- Status and control bit names can use inverted or hardware-specific polarity. For example SPI `RFE` has enum names for empty/not-empty, and flow-control stall uses RDY pin assertion semantics.
- L2CTL and SEC control registers contain lock bits. Code that sets these without a planned unlock/reset path may block further configuration.
- DMC timing, PHY, pad, power, and refresh settings can break external memory access if programmed in the wrong order or with the wrong board-specific values.
- SEC0 expands 140 source control/status registers as individual macros. Any source index mapping error must be checked against the BF608 event table, not just this address sequence.

## Unresolved Cross-Chunk References

- `SPI_SLVSEL` begins before line 10834. This chunk lacks the initial `BITP_SPI_SLVSEL_*` definitions and the first `SSEL7` low/mask lines, so the complete slave-select register layout requires the previous chunk.
- Earlier SPI register groups such as control, clock, delay, FIFO watermarks, and data registers are outside this range. The complete SPI programming model cannot be reconstructed from this chunk alone.
- The `DMA Channel Registers` address map begins in this chunk, but any surrounding comments, generation metadata, or preceding peripheral maps are outside the chunk.
- `SEC_CCTL` continues after line 13732. This chunk includes `LOCK`, `NMIEN`, and the `BITM_SEC_CCTL_WFI` line, but the WFI enum values plus `RESET` and `EN` masks/enums are in the next chunk.
- SEC bitfield layouts after `SEC_CCTL`, including `SEC_CSTAT` and source/fault/global field definitions, are outside this chunk even though the SEC0 addresses are listed here.
- The companion typed pointer API in `cdefBF608.h` is cross-file. It should be checked to confirm every `REG_*` macro here has the expected volatile pointer width and pointer-valued register type.
- Reset values, reserved-bit handling, interrupt routing, DMA source/peripheral mapping, SEC source ID meanings, and board-specific DMC configuration are not available in this generated macro chunk.
