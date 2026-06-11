# Research: sources/bpf-next/drivers/pwm/core.c

Source group: `group-003115-9a2a0dee5d19`
Grouped report: `Docs/researches/groups/group-003115-9a2a0dee5d19_research.md`

## `sources/bpf-next/drivers/pwm/core.c`
- Purpose: PWM subsystem core implementing chip registration, consumer lookup/request lifecycle, waveform/state APIs, sysfs export, chardev IOCTL ABI, optional GPIO emulation, debugfs, and DT/ACPI/static-table discovery.
- Important symbols/configuration: `pwm_lock` protects global chip registry `pwm_chips`; `pwmchip_lock()` switches between spinlock/mutex per chip via `chip->atomic`; waveform helpers (`pwm_wf_valid`, `pwm_wf2state`, `pwm_state2wf`, `pwm_set_waveform_might_sleep`) support new waveform-capable drivers; legacy state path centers on `__pwm_apply()`/`pwm_apply_might_sleep()`/`pwm_apply_atomic()`.
- Dependencies/integration: ties into OF (`of_pwm_get`, `of_pwm_xlate_with_flags`), ACPI (`acpi_pwm_get`), static lookup tables (`pwm_add_table`), sysfs class `pwm`, chardev minors, `trace/events/pwm.h`, debugfs, and optionally `CONFIG_PWM_DEBUG` and `CONFIG_PWM_PROVIDE_GPIO`.
- Risks: semantics differ between waveform drivers and `.apply()` drivers; exact/rounded waveform behavior is subtle and validated only if drivers implement both round directions correctly; request/release and suspend/export logic depend on careful flag transitions under locks; char-device IOCTLs expose ABI-sensitive structs from `<uapi/linux/pwm.h>`.
- Study notes: this file is the contract layer for all visible PWM drivers; when studying any backend, first classify it as waveform-based (`write_waveform`) or state-based (`apply`), because core behavior, GPIO support, and chardev exposure differ.
