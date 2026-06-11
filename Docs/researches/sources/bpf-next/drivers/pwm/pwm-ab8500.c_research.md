# Research: sources/bpf-next/drivers/pwm/pwm-ab8500.c

Source group: `group-003115-9a2a0dee5d19`
Grouped report: `Docs/researches/groups/group-003115-9a2a0dee5d19_research.md`

## `sources/bpf-next/drivers/pwm/pwm-ab8500.c`
- Purpose: PWM backend for ST-Ericsson AB8500 MFD hardware, exposing one PWM per platform device instance.
- Important symbols: `ab8500_pwm_apply()` converts requested period/duty into AB8500’s 1024-step/different-divisor encoding across `AB8500_PWM_OUT_CTRL1/2/7`; `ab8500_pwm_get_state()` reconstructs period/duty from register fields; `ab8500_pwm_chip.hwid` maps `pdev->id - 1`.
- Dependencies/integration: uses ABX500 MFD register helpers, `devm_pwmchip_alloc()`, and the core `.apply`/`.get_state` path; probe rejects invalid `pdev->id` outside `1..31`.
- Risks: only normal polarity is supported; period space is sparse/discrete and requests below the supported minimum are rejected; disabled output is emulated as low because hardware lacks explicit zero-duty representation.
- Study notes: the long frequency table comment is the key to the driver’s rounding model and hardware limits.
