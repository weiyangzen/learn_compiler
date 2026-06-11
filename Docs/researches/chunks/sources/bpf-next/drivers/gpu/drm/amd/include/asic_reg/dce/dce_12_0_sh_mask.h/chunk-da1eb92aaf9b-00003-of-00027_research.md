## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`

This chunk is a generated-style register bitfield mask header for AMD DCE 12.0 display hardware. It contains only `#define` constants, pairing `__SHIFT` and `__MASK` values for programming MMIO registers. Its purpose is to let driver code set, clear, and decode individual hardware fields without hardcoding bit positions.

Visible areas in this chunk are heavily concentrated in four blocks. `DMCU_*` macros describe the display microcontroller interface: interrupt enable/selection/status registers, firmware checksum sampling, scratch/comm registers, clock gating, and several performance-monitor interrupt groups. `DC_ABM1_*` macros cover adaptive backlight management and histogram/luma-statistics programming, including lock/update sequencing, sample rates, thresholds, overscan pixel values, and histogram result registers. `AZALIA_*` macros define HD-audio/DisplayPort-audio control fields such as DTO, DMA mode, CRC blocks, memory power state, codec capability/control registers, and port-connectivity reporting. `DAC_*` macros expose legacy analog DAC control bits: source select, CRC, sync tristate, autodetect, force output, powerdown, comparator, and FIFO status fields.

Important symbols/configuration patterns:
- Almost every register follows a strict `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK` convention, implying caller-side composition like `(value << SHIFT) & MASK`.
- Many interrupt status registers define paired `*_OCCURRED` and `*_CLEAR` names with the same shift/mask, reflecting write-1-to-clear hardware semantics rather than separate bits.
- Multiple register groups have lock/update coordination bits such as `*_REG_LOCK`, `*_UPDATE_PENDING`, `*_UPDATE_AT_FRAME_START`, and `*_IGNORE_MASTER_LOCK_EN`; ABM programming clearly depends on correct sequencing.
- Communication registers (`MASTER_COMM_*`, `SLAVE_COMM_*`) are byte-sliced into four 8-bit lanes, suggesting firmware/host mailbox traffic packed into 32-bit words.
- The performance-monitor families are sharded by hardware block (`DCI`, `DCO`, `DCCG`, `DCFE0-5`, `DCFEV0-1`, `WB`, `DCRX`) with parallel `STATUS`, `TO_UC_EN_MASK`, and `XIRQ_IRQ_SEL` register layouts.

Dependencies and integration role:
- This header is not executable by itself; it is a low-level dependency for display driver code that reads/writes DCE 12.0 registers.
- It must stay aligned with matching register-address headers and the underlying ASIC programming guide; these masks are only meaningful when paired with the correct register offsets.
- The naming shows it participates in several subsystems at once: DMCU firmware interaction, ABM/backlight control, DisplayPort receive paths, audio codec/control, perfmon interrupt routing, and analog DAC support.

Risks visible from the chunk:
- Because this is macro-only hardware metadata, the main failure mode is silent misprogramming if a caller uses the wrong register family or mixes similarly named groups such as `*_MASK`, `*_MASK_1`, `*_XIRQ_IRQ_SEL`, and `*_STATUS`.
- Locking/update bits in ABM/HGLS registers are easy to misuse; writing payload fields without respecting `LOCK`/`UPDATE_PENDING` semantics can cause missed-frame or stale double-buffered state.
- Write-1-to-clear status fields are easy to mishandle if treated like persistent state bits.
- Several masks are full-width or very large (`0xFFFFFFFFL`, `0x80000000L`), so signedness and shift-width assumptions matter in C expressions.
- This chunk appears to end mid-definition at `DAC_FIFO_STATUS`, so any analysis of that register is incomplete.

Study notes:
- Treat this file as a hardware schema, not business logic; value comes from grouping related register families and understanding naming regularity.
- For reverse-reading driver code, start from subsystem prefixes: `DMCU_`, `DC_ABM1_`, `AZALIA_`, `DAC_`.
- When tracing interrupt handling, follow the repeated trio: `*_STATUS`, `*_TO_UC_EN_MASK*`, `*_TO_UC_XIRQ_IRQ_SEL*`.
- When tracing backlight behavior, the ABM path here exposes both control knobs and telemetry/results, which usually means the runtime code will have distinct setup, trigger, and readback phases.
