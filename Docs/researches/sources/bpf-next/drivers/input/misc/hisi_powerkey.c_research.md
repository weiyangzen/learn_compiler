# Research: sources/bpf-next/drivers/input/misc/hisi_powerkey.c

Source group: `group-002022-9091d7452fe9`
Grouped report: `Docs/researches/groups/group-002022-9091d7452fe9_research.md`

## `sources/bpf-next/drivers/input/misc/hisi_powerkey.c`
- Purpose/flow: Hisilicon PMIC powerkey driver mapping named IRQs `"down"`, `"up"`, and `"hold 4s"` to `KEY_POWER` press/release and a toggle-style `KEY_RESTART` event.
- Key symbols/config/deps/study: `hi65xx_irq_info[]` drives probe-time IRQ registration, wake handling uses `pm_wakeup_dev_event()`/`pm_wakeup_event()` with `MAX_HELD_TIME`, and integration is a plain platform driver plus input device. Risk/study note: the restart path toggles based on the current input key bitmap rather than explicit hardware press/release pairs.
