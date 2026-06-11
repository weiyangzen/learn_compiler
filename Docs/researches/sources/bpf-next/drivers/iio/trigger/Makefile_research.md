# Research: sources/bpf-next/drivers/iio/trigger/Makefile

Source group: `group-001963-f18c9b00a2b0`
Grouped report: `Docs/researches/groups/group-001963-f18c9b00a2b0_research.md`

## `sources/bpf-next/drivers/iio/trigger/Makefile`
- **Purpose:** Build mapping for standalone trigger modules.
- **Key symbols/config:** Each `CONFIG_IIO_*_TRIGGER` selects its corresponding object file.
- **Dependencies:** Kbuild + config symbols from the trigger Kconfig.
- **Integration role:** Produces loadable/builtin trigger providers such as `iio-trig-hrtimer`, `iio-trig-interrupt`, and STM32 timer triggers.
- **Risks / study notes:** Ordering comment is respected better here than in some neighboring Makefiles; this file is mainly wiring, not behavior.
