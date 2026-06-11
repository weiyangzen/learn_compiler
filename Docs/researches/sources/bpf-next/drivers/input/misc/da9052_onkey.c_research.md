# Research: sources/bpf-next/drivers/input/misc/da9052_onkey.c

Source group: `group-002022-9091d7452fe9`
Grouped report: `Docs/researches/groups/group-002022-9091d7452fe9_research.md`

## `sources/bpf-next/drivers/input/misc/da9052_onkey.c`
- Purpose/flow: Platform onkey driver for the DA9052 PMIC; on IRQ it reads `DA9052_STATUS_A_REG`, reports `KEY_POWER`, and reschedules delayed work because the hardware only interrupts on assertion, not release.
- Key symbols/config/deps/study: `struct da9052_onkey`, `da9052_onkey_query()`, `DA9052_IRQ_NONKEY`, and a 50 ms `delayed_work` loop are the core pieces; it depends on the DA9052 MFD APIs plus the input core. Risk/study note: button release timing is synthetic and polling-based, so behavior depends on PMIC status-bit semantics rather than separate release interrupts.
