# Research: sources/bpf-next/drivers/pwm/pwm-axi-pwmgen.c

Source group: `group-003115-9a2a0dee5d19`
Grouped report: `Docs/researches/groups/group-003115-9a2a0dee5d19_research.md`

## `sources/bpf-next/drivers/pwm/pwm-axi-pwmgen.c`
- Purpose: waveform-based driver for Analog Devices AXI PWM Generator HDL IP.
- Important symbols: hardware waveform struct `axi_pwmgen_waveform { period_cnt, duty_cycle_cnt, duty_offset_cnt }`; round/read/write ops map directly onto period/duty/offset registers and commit via `AXI_PWMGEN_REG_RSTN_LOAD_CONFIG`; `axi_pwmgen_setup()` validates magic/version and reads channel count.
- Dependencies/integration: MMIO regmap, ADI common version macros, one mandatory AXI clock and optional external PWM clock, exclusive clock-rate lock, OF match `adi,axi-pwmgen-2.00.a`.
- Risks: writes re-synchronize all enabled channels, so one channel’s update can glitch others; only normal polarity; minimum period rounds up to one tick; hardware/channel count depends on HDL synthesis result read at runtime.
- Study notes: this is one of the clearest demonstrations of the PWM core’s full waveform path, including duty offset.
