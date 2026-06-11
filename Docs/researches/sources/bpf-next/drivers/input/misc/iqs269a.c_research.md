# Research: sources/bpf-next/drivers/input/misc/iqs269a.c

Source group: `group-002022-9091d7452fe9`
Grouped report: `Docs/researches/groups/group-002022-9091d7452fe9_research.md`

## `sources/bpf-next/drivers/input/misc/iqs269a.c`
- Purpose/flow: Complex Azoteq IQS269A I2C/regmap driver that caches a full configuration image, initializes/calibrates the touch controller, registers one keypad plus up to two slider devices, and reports prox/touch/deep/gesture events from IRQ-driven status reads.
- Key symbols/config/deps/study: `struct iqs269_sys_reg` mirrors the writable register block, `struct iqs269_private` tracks keycodes, slider codes, hall mode, and ATI state, and `iqs269_parse_prop()` consumes many `azoteq,*` properties (channel masks, thresholds, sliders, hall, suspend mode, gesture timing); dependencies are `regmap`, threaded IRQs, input core, sysfs groups, and OF match data that encode OTP options. Risk/study note: register meaning changes under OTP modes (notably touch-hold vs. slider 1), raw slider streaming requires event-mode adjustments, unsolicited register reads require IRQ masking plus `iqs269_irq_wait()`, and keypad registration is intentionally deferred until ATI completion and initial state reporting.
