# Research: sources/bpf-next/include/uapi/linux/pwm.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/pwm.h`
- Purpose/integration: character-device ioctl ABI for exclusive reservation and waveform programming of PWM channels.
- Key symbols/deps: depends on `linux/ioctl.h` and `linux/types.h`; defines `struct pwmchip_waveform` with period/duty/offset in ns, plus request/free/get/round/set ioctls.
- Risks/study notes: comments explicitly distinguish rounded versus exact programming semantics; a `period_length_ns` of zero means disabled, and exact-set may fail with `-EDOM` if hardware cannot realize the waveform.
