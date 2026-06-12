# Chunk Research: chunk_4871e42f5c9f_0003

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF608.h`
Line range: 5347-8171

## Scope

This chunk is a slice of the generated ADSP-BF608 register definition header. It contains C preprocessor constants only: memory-mapped register addresses, bit-position macros, bit-mask macros, and enumerated field values. There are no functions, structs, runtime variables, or executable branches in this range.

The range begins inside the `PINT_PINSTATE` mask list at `BITM_PINT_PINSTATE_PIQ14` and ends after the `PWM_DLYD` delay-value mask. It fully covers several module sections (`SMC`, `WDOG`, `EPPI`, `PIXC`, most visible `PVP` definitions, and the opening shared `PWM` definitions) while cutting across neighboring PINT and PWM groups.

Visible macro counts in this chunk:

- 409 `REG_*` address macros.
- 562 `BITP_*` bit-position macros.
- 577 `BITM_*` bit-mask macros.
- 494 `ENUM_*` symbolic field-value macros.

## API Surface

The exported API is macro-only. Downstream C or assembly code includes this header and uses the macros to access ADSP-BF608 memory-mapped peripheral registers. The common pattern is:

- `REG_<INSTANCE>_<REGISTER>` names expose absolute MMR addresses such as `REG_SMC0_GCTL`, `REG_EPPI0_CTL`, `REG_PVP0_CTL`, and `REG_PWM0_CTL`.
- `BITP_<MODULE>_<REGISTER>_<FIELD>` gives a field's low-bit position.
- `BITM_<MODULE>_<REGISTER>_<FIELD>` gives the already-shifted field mask, wrapped with `_ADI_MSK(..., uint32_t)` or `_ADI_MSK(..., uint16_t)`.
- `ENUM_<MODULE>_<REGISTER>_<VALUE>` gives named encoded values for selectable states such as enable/disable, mode, polarity, interrupt mask/unmask, transfer type, pixel format, PVP block ID, or PWM timer reference.

Major visible module APIs:

- PINT continuation: low half of `PINT_PINSTATE` masks and complete `PINT_LATCH` position/mask macros for pin interrupt latch bits `PIQ31` through `PIQ0`.
- SMC0 static memory controller: grant control/status plus bank 0-3 control, timing, and extended-timing register addresses and shared `SMC_*` field macros.
- WDOG0/WDOG1 watchdog timers: control/count/status register addresses and `WDOG_CTL` rollover/enable fields.
- EPPI0/EPPI1/EPPI2 enhanced parallel peripheral interfaces: instance register maps and shared status, count, delay, frame/line, clock-divisor, control, FS2, interrupt mask, clipping, and `CTL2` macros.
- PIXC0 pixel compositor: register map for overlay geometry, transparency, conversion coefficients, bias, transparency color, interrupt state, revision, and corresponding field macros.
- PVP0 pixel/vector processor: a large register map and shared field macros for global control, interrupt mask/status/latch/request, OPF, PEC, IIM, ACU, UDS, IPF, CNV, THC, and PMA blocks.
- PWM0/PWM1 pulse-width modulators: instance register maps and shared control, channel configuration, trip configuration, status, interrupt mask/latch, chop, dead-time, sync-width, timer, and channel delay field macros up to `PWM_DLYD`.

## Control Flow

There is no runtime control flow. The only ordering is declarative and generated:

1. Emit a module banner.
2. Emit per-instance `REG_*` absolute address macros.
3. Emit shared register field groups with all `BITP_*` positions first.
4. Emit matching `BITM_*` masks and, where applicable, `ENUM_*` field values.
5. Repeat the same pattern for repeated banks, channels, pipes, and instances.

Runtime behavior is external. Code using this header will combine address macros with volatile MMR access helpers, then use the bit masks and enum values for read/modify/write sequences. This chunk does not encode access ordering, locking, reset sequencing, read-only/write-one-to-clear semantics, or timing constraints.

## State And Register Groups

Lines 5347-5430 finish PINT state/latch definitions. The chunk starts with `PINT_PINSTATE` masks for interrupt bits 14 down to 0, then defines `PINT_LATCH` positions and masks for all 32 pin interrupt latch bits.

Lines 5432-5679 define SMC0. The register map covers one static memory controller instance at `0xFFC16004` through `0xFFC16044`, with four banks. Shared fields cover bus grant disable/status, bank enable, memory access mode, select control, ARDY enable/polarity/abort, page size, burst clock/type, read/write setup/hold/access timing, and extended timing fields such as page wait states, idle time, transition time, pre-access, and pre-setup.

Lines 5681-5710 define watchdog timer addresses and `WDOG_CTL`. Two watchdog instances are mapped at `0xFFC17000` and `0xFFC17800`. The visible control fields expose watchdog rollover status and watchdog enable encoding.

Lines 5712-6116 define three EPPI instances at `0xFFC18000`, `0xFFC18400`, and `0xFFC18800`. The shared EPPI state includes frame/line counts, horizontal/vertical counts and delays, clock divisor, status latches for transfer and FIFO conditions, ITU/preamble/frame/line errors, control fields for packing, DMA mode, RGB/YUV ordering, split/compression/sign extension, internal clock/frame-sync generation, blanking, interlaced/progressive mode, field select, sync mode, transfer type, direction, enable, FS2 blanking/active dimensions, interrupt mask fields, clipping thresholds, and `CTL2` finish behavior.

Lines 6118-6259 define PIXC0 at `0xFFC19000`. The state model is an overlay/compositing engine: pixels/lines per frame, overlay A/B geometry, transparency ratios, interrupt state, color conversion coefficients (`CONRY`, `CONGU`, `CONBV`), conversion bias, transparency color, and revision. Field macros encode input/output data formats, overlay enables, transparent color enable, up/down sampling mode, conversion matrix entries, bias vector entries, and revision IDs.

Lines 6261-7553 define PVP. The chunk starts with block-level IDs for graph-style PVP blocks (`GCFG`, `OPF0-3`, `PEC`, `IIM0-1`, `ACU`, `UDS`, `IPF0-1`, `CNV0-3`, `THC0-1`, `PMA`), then maps the PVP0 register space from `0xFFC1A000` through `0xFFC1A600`. Shared fields cover:

- Global revision/control and camera/memory pipe enables.
- Interrupt mask/status/latch/request fields for ACU saturation/divide errors, IIM overflow, THC report-ready, pipe ready/drain, camera-pipe overrun, first-pixel events, DDE stall errors, MMR write errors, and data-complete conditions.
- OPF and OPF3 routing and data-size controls.
- PEC configuration/control and edge/zero-crossing thresholds.
- IIM configuration, mode, width, scaling, and overflow coordinate status.
- ACU configuration and arithmetic selection for sum/product/divide, accumulator, shift, min/max, offset/factor/shift constants.
- UDS configuration and averaging/output-size/filter-tap fields.
- IPF camera/memory pipe configuration, pipe drain/status enable, color space/data format, port enables, pack/unpack, sign extension, tag, frame/count/position/status fields.
- CNV configuration/control and a 5x5 coefficient matrix plus scale factor.
- THC histogram/RLE configuration/control and PMA routing.

Lines 7555-8171 define PWM0/PWM1 addresses and the start of shared PWM fields. Two PWM instances are mapped at `0xFFC1B000` and `0xFFC1B400`. Shared fields cover module enable, emulation behavior, software trip, external/internal sync, internal sync reference timer, per-channel delay-counter enables, channel chopping and high/low polarity, low-side mode, timer reference, trip source/mode configuration for TRIP0/TRIP1, trip/status and interrupt mask/latch fields, chop divisor, dead time, sync pulse width, timer periods `TM0-TM4`, and channel delay values `DLYA-DLYD`.

## Dependencies

This chunk depends on file-level definitions outside the range:

- `_ADI_MSK(mask, type)` is defined near the top of the file and changes behavior for assembly versus C. In C it casts masks to `uint32_t` or `uint16_t`; in assembly it leaves literal constants uncast.
- The include guard, generated-header metadata, MISRA pragmas, and module-presence macros are outside this chunk.
- The fixed-width type names used in `_ADI_MSK(..., uint32_t)` and `_ADI_MSK(..., uint16_t)` must be available in the consuming translation environment through surrounding platform headers or compiler-provided definitions.

Hardware and integration dependencies:

- The absolute `REG_*` addresses are ADSP-BF608-specific MMR addresses. They must match the silicon/reference manual and any linker/startup assumptions for Blackfin memory-mapped I/O.
- Correct behavior depends on external volatile register access helpers or direct MMR access code. This header only gives numeric constants.
- Repeated shared field macros such as `SMC_B0CTL` through `SMC_B3CTL`, PVP common interrupt fields, and PWM channel fields assume identical layout across banks/channels/instances.
- PVP comments explicitly state that `PVP_IMSK`, `PVP_ILAT`, and `PVP_IREQ` share the common `ENUM_PVP_*` definitions located with `PVP_STAT`, creating an intra-chunk dependency on the `PVP_STAT` enum block.

## Risks

- Boundary risk: the chunk starts at line 5347 inside `PINT_PINSTATE`; masks for `PIQ31` through `PIQ15` and all `BITP_PINT_PINSTATE_*` positions are in the previous chunk.
- Boundary risk: the chunk ends immediately before `PWM_ACTL`; channel A control fields and the matching B/C/D control field groups continue in the next chunk.
- Generated-header drift risk: any manual edit to a mask, position, enum value, or address can compile cleanly while producing incorrect hardware access.
- Width risk: most masks use `uint32_t`, but PIXC transparency and interrupt macros use `uint16_t`. Consumers that assume all masks are 32-bit may still compile but can obscure intended register width.
- Read/write semantics risk: status, latch, interrupt request, trip, FIFO error, overflow, and watchdog rollover fields may have side effects when read or written, but this chunk does not say which bits are read-only, write-one-to-clear, sticky, self-clearing, or reserved.
- Reserved/undefined bit risk: several control masks leave gaps or expose compact fields without named enum coverage. Callers must preserve unrelated bits during read/modify/write sequences.
- Repetition risk: SMC bank 0-3, EPPI0-2, PVP CNV0-3/THC0-1, and PWM0-1/channel A-D patterns are highly similar. Downstream copy/paste mistakes can select the wrong instance, channel, or bank while using a syntactically valid macro.
- Safety risk: PWM trip, watchdog enable, SMC timing, and PVP/EPPI DMA-facing controls affect hardware-level operation. Invalid combinations can cause faults, bus timing problems, stalled pipelines, or unsafe output behavior.

## Unresolved Cross-Chunk References

- Previous chunk: full `PINT_PINSTATE` context is incomplete here. The previous chunk should define the section banner, positions, and high-bit masks for pin-state bits above `PIQ14`.
- Previous chunk or file prologue: `_ADI_MSK`, include guard, MISRA handling, generation metadata, and module availability macros are outside this line range.
- Next chunk: `PWM_ACTL` starts at line 8173, so the next chunk must cover channel control masks/enums and likely the remaining PWM duty-cycle/channel-control groups.
- Whole-file merge: this chunk cannot determine all modules in `defBF608.h`, whether later peripherals reuse enum names, or whether file epilogue conditionals alter inclusion behavior.
- Integration context: no call sites are visible, so access width, volatile semantics, endian assumptions, interrupt-clearing conventions, and hardware initialization order must be resolved from consumers or the BF608 hardware documentation.
