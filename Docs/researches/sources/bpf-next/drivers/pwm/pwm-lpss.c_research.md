# Research: sources/bpf-next/drivers/pwm/pwm-lpss.c

Source group: `group-003116-2e40a244382a`
Grouped report: `Docs/researches/groups/group-003116-2e40a244382a_research.md`

## `sources/bpf-next/drivers/pwm/pwm-lpss.c`
- Purpose: shared Intel LPSS PWM core implementing actual waveform programming, state decoding, and runtime-PM-aware enable/disable.
- Important symbols/config: exported `pwm_lpss_*_info` tables define `clk_rate`, `npwm`, `base_unit_bits`, `bypass`, and AML quirks; `pwm_lpss_prepare()` computes `base_unit` and `on_time_div`; `PWM_SW_UPDATE` handshaking is enforced before every write.
- Dependencies/integration: consumed by both PCI and platform wrappers; relies on runtime PM being active around register access; supports up to `LPSS_MAX_PWMS`.
- Risks/study notes: writing while `PWM_SW_UPDATE` is still set can freeze updates, so `pwm_lpss_wait_for_update()` is the key safety logic; polarity is fixed to normal in `get_state()` and the interface is built around a single control register per PWM.
