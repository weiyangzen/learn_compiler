# Research: sources/bpf-next/include/linux/mfd/mxs-lradc.h

Source group: `group-003778-5b01db94337c`
Grouped report: `Docs/researches/groups/group-003778-5b01db94337c_research.md`

## `sources/bpf-next/include/linux/mfd/mxs-lradc.h`
Purpose: register and runtime definitions for the Freescale/NXP MXS low-resolution ADC block, including touchscreen and touch-button multiplexing.

Important symbols/configuration: register offsets and bitfield builders cover control (`LRADC_CTRL0/1/2/4`), status, channel data (`LRADC_CH(n)`), and delay-engine programming (`LRADC_DELAY(n)`). Capacity constants describe delay channels, mapped channels, and total channels. `CHAN_MASK_TOUCHBUTTON`, `CHAN_MASK_TOUCHSCREEN_4WIRE`, and `CHAN_MASK_TOUCHSCREEN_5WIRE` encode which ADC channels become unavailable when special touch modes are active. `enum mxs_lradc_id` distinguishes IMX23 vs IMX28 behavior, `enum mxs_lradc_ts_wires` captures touchscreen wiring, `struct mxs_lradc` stores runtime mode, and `mxs_lradc_irq_mask()` returns SoC-specific IRQ masks.

Dependencies: includes bitops, I/O helpers, and `stmp_device.h`. The runtime struct references a `struct clk *`.

Integration role: shared hardware contract for MFD child drivers that use the LRADC block for generic sampling, buffered capture, or touch input.

Risks: several macros use raw shifts and unvalidated channel numbers, so callers must bound-check indices. The channel-sharing policy is documented in comments rather than enforced by types. `mxs_lradc_irq_mask()` returns `0` for unknown SoC IDs, which is safe but easy to miss if initialization is wrong.

Study notes: the delay engine runs at `2000 Hz`, so timing conversions are not register-native milliseconds. The long comment about shared channels is central to correct use of the block.
