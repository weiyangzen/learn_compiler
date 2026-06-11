# Research: sources/bpf-next/drivers/platform/x86/winmate-fm07-keys.c

Source group: `group-003093-2f61ca75fb9e`
Grouped report: `Docs/researches/groups/group-003093-2f61ca75fb9e_research.md`

## `sources/bpf-next/drivers/platform/x86/winmate-fm07-keys.c`
- Purpose/integration: simple polled input driver for five front-panel buttons on Winmate FM07/FM07P systems, instantiated only after a DMI match and backed by a synthetic platform device.
- Key symbols/deps/risks: `fm07keys_poll()` talks directly to EC I/O ports `0x6c/0x68`, issues `EC_CMD_READ` for `EC_ADDR_KEYS`, and maps five inverted status bits to `KEY_F13`..`KEY_F17`; `fm07keys_probe()` requests I/O regions and uses `input_setup_polling()` with a 20 ms interval. Risks are direct port I/O fragility, polling latency, and dependence on hardcoded EC protocol without interrupts.
