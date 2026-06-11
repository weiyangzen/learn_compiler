# Research: sources/bpf-next/sound/soc/intel/boards/bytcht_da7213.c

Source group: `group-004360-1c94a5974168`
Grouped report: `Docs/researches/groups/group-004360-1c94a5974168_research.md`

## `sources/bpf-next/sound/soc/intel/boards/bytcht_da7213.c`
- **Purpose:** Baytrail/Cherrytrail machine driver for Dialog DA7213 with simple SSP2 I2S hookup and codec PLL lifecycle management on stream start/stop.
- **Important symbols/config:** `codec_fixup()` converts default SSP2 TDM to 2-channel 24-bit I2S; `aif1_hw_params()` sets codec sysclk from 19.2 MHz MCLK and starts codec PLL; `aif1_hw_free()` stops the PLL; FE startup locks rate to 48 kHz.
- **Dependencies:** ASoC, ACPI device lookup for runtime codec naming, DA7213 codec definitions, Atom SST controls.
- **Integration role:** Standard Atom layout: two FEs (`Audio`, `Deep-Buffer Audio`) plus one BE (`SSP2-Codec` to `da7213-hifi`), with SOF naming fallback in probe.
- **Risks:** The BE ops object is named `ssp2_ops` but actually owns codec clock/PLL lifetime, so changes to stream semantics can affect codec stability. Static dai-link mutation and global card mutation are again per-probe side effects.
- **Study notes:** This is one of the cleaner examples of the Atom machine-driver template: dynamic ACPI codec-name fixup, platform-name fixup, SOF naming switch, then card registration.
