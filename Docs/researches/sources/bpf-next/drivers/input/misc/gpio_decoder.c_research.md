# Research: sources/bpf-next/drivers/input/misc/gpio_decoder.c

Source group: `group-002022-9091d7452fe9`
Grouped report: `Docs/researches/groups/group-002022-9091d7452fe9_research.md`

## `sources/bpf-next/drivers/input/misc/gpio_decoder.c`
- Purpose/flow: Polling platform input driver that reads multiple GPIO lines as a binary-encoded number and reports the decoded value as one absolute axis.
- Key symbols/config/deps/study: `gpio_decoder_get_gpios_state()`, `gpiod_get_array_value_cansleep()`, `input_setup_polling()`, and properties `linux,axis` plus optional `decoder-max-value` are the main configuration points; it depends on GPIO array descriptors, bitmap helpers, and polled input. Risk/study note: it enforces `2..31` GPIOs, does no debounce, and the default axis max is the full bit-width range rather than a validated subset.
