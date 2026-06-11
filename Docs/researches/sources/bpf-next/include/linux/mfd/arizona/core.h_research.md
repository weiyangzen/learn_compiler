# Research: sources/bpf-next/include/linux/mfd/arizona/core.h

Source group: `group-003773-cd2a25db241a`
Grouped report: `Docs/researches/groups/group-003773-cd2a25db241a_research.md`

## `sources/bpf-next/include/linux/mfd/arizona/core.h`
Purpose: internal core header for Wolfson/Cirrus “Arizona” audio MFD devices, defining device types, core state, IRQ namespace, notifier plumbing, and chip-specific patch hooks.

Important symbols/configuration:
- `enum arizona_type` identifies supported chips (`WM5102`, `WM5110`, `WM8997`, `WM8280`, `WM8998`, `WM1814`, `WM1831`, `CS47L24`).
- IRQ IDs `ARIZONA_IRQ_*` define a 75-entry logical interrupt space spanning GPIO/jack detect/DSP/FLL/clock/error/short-circuit events.
- `struct arizona` is the central runtime object: `regmap`, device, supplies, `dcvdd`, platform data, IRQ chips, clock refs, MCLK handles, DAPM pointer, TDM settings, DAC compensation state, and notifier chain.
- Exported helpers manage 32 kHz clock reference counting and IRQ request/free/wake.
- Patch hooks (`wm5102_patch()`, `wm5110_patch()`, etc.) encode per-chip post-probe register fixups.

Dependencies/integration:
- Depends on clk, interrupt, notifier, regmap, regulator consumer, and `arizona/pdata.h`.
- Serves as the internal shared state for codec, jack-detect, regulator, GPIO, and DSP-facing Arizona subdrivers.

Risks:
- The IRQ namespace is large and multi-function; consumers must request the correct logical IRQ rather than raw regmap IRQ indices.
- `wm5102_patch()` is conditionally stubbed to return `0` when the config is off, so feature absence can look like success.
- Core state mixes power, clocks, audio-routing state, and notifier infrastructure; ordering bugs are plausible in users.

Study notes:
- `struct arizona` is the real “hub” object for the family.
- `blocking_notifier_head notifier` plus `arizona_call_notifiers()` shows the core is used as an event fanout point beyond pure IRQ handling.
