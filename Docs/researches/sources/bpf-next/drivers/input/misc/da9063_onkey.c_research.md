# Research: sources/bpf-next/drivers/input/misc/da9063_onkey.c

Source group: `group-002022-9091d7452fe9`
Grouped report: `Docs/researches/groups/group-002022-9091d7452fe9_research.md`

## `sources/bpf-next/drivers/input/misc/da9063_onkey.c`
- Purpose/flow: Shared onkey driver for DA9063/DA9062/DA9061; IRQ classifies short vs. long press, delayed work polls for release, and fault-log handling can clear `KEY_RESET` then issue a PMIC shutdown command.
- Key symbols/config/deps/study: `struct da906x_chip_config` abstracts register/mask differences, `da9063_poll_on()` handles release and shutdown sequencing, and `dlg,disable-key-power` changes long-press behavior; dependencies are `regmap`, `devm_delayed_work_autocancel`, platform IRQs, wake IRQ support, and input. Study note: integration is via OF match data plus parent regmap, not chip-specific code duplication.
