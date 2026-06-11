# Research: sources/bpf-next/include/linux/mfd/arizona/pdata.h

Source group: `group-003773-cd2a25db241a`
Grouped report: `Docs/researches/groups/group-003773-cd2a25db241a_research.md`

## `sources/bpf-next/include/linux/mfd/arizona/pdata.h`
Purpose: platform-data definitions for Arizona-family devices, mainly GPIO defaults, clocking, jack/mic detection, biasing, input/output mode, and regulator-related configuration.

Important symbols/configuration:
- Bitfield macros `ARIZONA_GPN_*` define the packed GPIO default register format.
- Size constants (`ARIZONA_MAX_GPIO`, `ARIZONA_MAX_INPUT`, `ARIZONA_MAX_MICBIAS`, `ARIZONA_MAX_OUTPUT`, `ARIZONA_MAX_AIF`, `ARIZONA_MAX_PDM_SPK`) bound platform arrays.
- `struct arizona_micbias`, `struct arizona_micd_config`, and `struct arizona_micd_range` model mic-bias electrical settings and accessory-detection policy.
- `struct arizona_pdata` is extensive: reset GPIO, MICVDD/LDO1 regulator pdata, clock source, IRQ flags, GPIO defaults, AIF channel counts, jack-detect policy, HPDET settings, mic-detect timings/ranges/configs, DMIC refs, micbias configs, input modes, output mono/volume limits, PDM speaker format/mute, optional legacy IRQ GPIO, and general-purpose switch control.

Dependencies/integration:
- Includes DT bindings plus Arizona regulator pdata headers.
- Consumed by the Arizona core and likely by codec/jack-detect/regulator subdrivers.

Risks:
- Many arrays are indexed by implicit hardware order; wrong ordering will misconfigure inputs/outputs/biases without type-level protection.
- The header mixes electrical characteristics, policy, and board routing in one struct, increasing configuration surface area.
- `CONFIG_GPIOLIB_LEGACY` gates `irq_gpio`, so code using it must be config-aware.

Study notes:
- This file is board-integration heavy; the mic-detect and headset-identification fields are the densest part.
- `gpio_defaults[]` uses the packed `ARIZONA_GPN_*` bitfield format, so understanding those masks is essential for any board file review.
