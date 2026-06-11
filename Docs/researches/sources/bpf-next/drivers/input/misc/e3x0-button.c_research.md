# Research: sources/bpf-next/drivers/input/misc/e3x0-button.c

Source group: `group-002022-9091d7452fe9`
Grouped report: `Docs/researches/groups/group-002022-9091d7452fe9_research.md`

## `sources/bpf-next/drivers/input/misc/e3x0-button.c`
- Purpose/flow: Minimal Ettus E3x0 platform power-button driver with separate press and release IRQs mapped directly to `KEY_POWER`; press also emits a wakeup event.
- Key symbols/config/deps/study: `e3x0_button_press_handler()`, `e3x0_button_release_handler()`, named IRQs `"press"`/`"release"`, OF compatible `"ettus,e3x0-button"`, and simple PM wake enable/disable on the press IRQ; it depends on devm input/IRQ helpers only. Risk/study note: there is no debounce or state validation, so correctness is delegated entirely to the platform IRQ wiring.
