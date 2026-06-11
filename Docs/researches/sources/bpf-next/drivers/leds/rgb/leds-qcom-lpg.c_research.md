# Research: sources/bpf-next/drivers/leds/rgb/leds-qcom-lpg.c

Source group: `group-002068-3fe36ad6bad3`
Grouped report: `Docs/researches/groups/group-002068-3fe36ad6bad3_research.md`

## `sources/bpf-next/drivers/leds/rgb/leds-qcom-lpg.c`
- Purpose: Qualcomm PMIC LPG/PWM/TRILED driver that exposes channels both as LED class devices and as a PWM chip; supports single-color, multicolor, blink, and pattern playback.
- Important symbols/config: `struct lpg`, `lpg_channel`, `lpg_led`, `lpg_data`; register blocks for LPG/TRILED/LUT/SDAM; DT properties `reg`, `color`, `default-state`, `linux,default-trigger`, `qcom,dtest`, `qcom,power-source`, and `nvmem-names`.
- Dependencies/integration: uses `regmap` for PMIC register IO, LED core including multicolor APIs, PWM core, `nvmem` for SDAM-backed pattern engines, and Qualcomm PBS triggers; `lpg_probe()` selects per-PMIC layouts from `lpg_of_table`.
- Risks/study notes: many `regmap_write()`/`nvmem_device_write()` calls in apply paths ignore return values; pattern/LUT management is subtle, especially SDAM vs register LUT backends; `lpg_lut_free()` skips clearing length-1 allocations, which is worth checking against the palindrome/ping-pong shortening path.
