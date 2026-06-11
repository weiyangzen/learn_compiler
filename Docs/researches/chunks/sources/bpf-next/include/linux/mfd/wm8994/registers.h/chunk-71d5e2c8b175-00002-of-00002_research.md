## `sources/bpf-next/include/linux/mfd/wm8994/registers.h`

This chunk is a hardware register-definition header for Wolfson/Cirrus WM8994-family devices, with later sections covering WM8958 DSP2-specific registers. It does not implement logic; it defines the register/bitfield ABI that codec/MFD/ASoC drivers use to read, mask, and write device state reliably.

Important symbols and configuration:
- `WM8994_*_EINT`, `*_MASK`, `*_SHIFT`, `*_WIDTH` define interrupt-status bitfields for `R1840` and `R1841`, including GPIO external interrupts (`GP1`..`GP11`), thermal events, mic detect/short, FLL/SRC lock, FIFO errors, and DRC signal detect.
- `WM8994_*_STS` mirrors many of the same events in `R1842` as raw status bits, separating latched/interrupt-visible state from underlying hardware state.
- `WM8994_IM_*` defines per-source interrupt mask bits in `R1848` and `R1849`, plus global IRQ masking via `WM8994_IM_IRQ` in `R1856`.
- `WM8994_*_DB` in `R1864` controls debounce for selected IRQ sources, especially thermal and microphone-related events.
- `WM8958_DSP2_*` covers DSP2 enable/config (`R2304`/`R2305`), firmware/build metadata (`R2560`..`R2565`), and execution control (`R2573`) with run/stop bits.

Dependencies and integration role:
- The header’s consumers are driver code that performs register I/O, typically through Linux register-access helpers such as regmap-style masked updates. The visible file itself is dependency-light: it contributes constants only.
- These constants are effectively part of the hardware ABI. Any driver handling WM8994/WM8958 interrupts, debounce setup, microphone jack detection, clock-lock monitoring, or DSP2 lifecycle control depends on these exact values.
- The repeated `MASK`/`SHIFT`/`WIDTH` pattern supports generic bitfield extraction/composition helpers and reduces magic numbers in driver code.

Risks:
- The interface is entirely macro-based, so there is no type safety; mixing `*_EINT`, `*_STS`, and `IM_*` fields is easy and would silently target the wrong register semantics.
- Very similar naming across interrupt status, raw status, and mask registers increases the chance of driver bugs when acknowledging or enabling interrupts.
- DSP2 control bits such as `RUN`, `RUNR`, `STOP`, `STOPI`, `STOPS`, and `STOPC` look stateful and easy to misuse without the datasheet or calling code that defines required sequencing.
- This chunk starts mid-file, so any shared register-number macros, comments, or family-variant guards outside the visible region are unavailable here.

Study notes:
- Read this as three clusters: interrupt-reporting (`R1840`..`R1842`), interrupt-masking/debounce (`R1848`..`R1864`), and WM8958 DSP2 control/metadata (`R2304` onward).
- For each symbol family, the suffix encodes semantics: `EINT` = interrupt status, `STS` = raw status, `IM_` = mask, `DB` = debounce.
- The WM8958-prefixed portion indicates this header spans related codec variants, so consumers likely branch by chip ID while reusing one register namespace.
