# Research: sources/bpf-next/include/linux/mfd/atmel-hlcdc.h

Source group: `group-003774-7007ae947668`
Grouped report: `Docs/researches/groups/group-003774-7007ae947668_research.md`

## `sources/bpf-next/include/linux/mfd/atmel-hlcdc.h`
- Purpose: shared register/bit definitions and shared state for Atmel HLCDC/XLCDC multi-function display controller blocks.
- Important symbols: control/status offsets (`ATMEL_HLCDC_EN`, `SR`, `IER`, etc.), signal/pixel-clock bitfields, layer update bits for XLCDC, and `struct atmel_hlcdc` holding the shared `regmap`, clocks, and IRQ.
- Dependencies/integration: depends on `clk` and `regmap`; meant to be used by MFD children like DRM/display/pwm/layer drivers that all need the same register block and clocks.
- Risks: `ATMEL_HLCDC_SIG_CFG` expands to `LCDCFG(5)`, but only `ATMEL_HLCDC_CFG(i)` is defined in this header. That implies an external macro dependency or a typo; either way, this header is not self-contained. Also, many register bits are reused between HLCDC and XLCDC variants with slight semantic differences.
- Study notes: the shared `struct atmel_hlcdc` is the real integration hinge; the macro set mostly encodes clocking, synchronization, and per-layer update signaling.
