# Research: sources/bpf-next/include/linux/gpio.h

Source group: `group-003759-1234ac02f2b3`
Grouped report: `Docs/researches/groups/group-003759-1234ac02f2b3_research.md`

## `sources/bpf-next/include/linux/gpio.h`
Purpose: legacy top-level GPIO include retained for old global-number GPIO users, explicitly discouraged for new code. Key symbols/configuration: old integer-based APIs (`gpio_request`, `gpio_direction_*`, `gpio_get/set_value`, `gpio_to_irq`), legacy flags `GPIOF_*`, and `CONFIG_GPIOLIB`/`CONFIG_GPIOLIB_LEGACY` stub paths. Dependencies/integration: thin compatibility layer over descriptor-based `gpiod_*` APIs when GPIOLIB exists. Risks/study notes: header comment is the main message: new code should use consumer/driver-specific headers; fallback stubs often `WARN_ON`, so accidental use without GPIOLIB is noisy.
