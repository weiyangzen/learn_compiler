# Research: sources/bpf-next/include/linux/mfd/qnap-mcu.h

Source group: `group-003779-47a9ac0cff72`
Grouped report: `Docs/researches/groups/group-003779-47a9ac0cff72_research.md`

## `sources/bpf-next/include/linux/mfd/qnap-mcu.h`
- Purpose: shared interface for the QNAP MCU MFD driver and its children.
- Important symbols/configuration: `struct qnap_mcu_variant` describes board-specific serial characteristics and capabilities (`baud_rate`, drive count, PWM bounds, `usb_led` presence); `qnap_mcu_exec()` and `qnap_mcu_exec_with_ack()` expose the raw request/reply command channel.
- Dependencies/integration: only uses basic types; child drivers are expected to receive a `struct qnap_mcu *` from the core and speak the device protocol through the exec helpers.
- Risks/study notes: protocol framing is intentionally abstracted away, but this header provides no command IDs or reply layouts, so correctness depends entirely on caller-side protocol knowledge. Study command byte sequences in users of `qnap_mcu_exec*()`.
