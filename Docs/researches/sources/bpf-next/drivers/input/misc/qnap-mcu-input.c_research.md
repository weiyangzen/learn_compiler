# Research: sources/bpf-next/drivers/input/misc/qnap-mcu-input.c

Source group: `group-002024-e0afc5f2fded`
Grouped report: `Docs/researches/groups/group-002024-e0afc5f2fded_research.md`

## `sources/bpf-next/drivers/input/misc/qnap-mcu-input.c`
QNAP MCU-backed polled input driver that reads power-button state via MCU command `{'@','C','V'}` and emits sound requests back to the MCU for `SND_BELL` / `SND_TONE`. Main pieces are `struct qnap_mcu_input_dev`, polling callback `qnap_mcu_input_poll()`, and `beep_work` that sends either command `'2'` or `'3'` through `qnap_mcu_exec_with_ack()`. Dependencies are the parent `qnap_mcu` MFD interface and input polling support. Integration role is thin command translation; main risks are that malformed replies are only shape-checked by command echo and beeper timing is delegated entirely to MCU firmware.
