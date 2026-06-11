# Research: sources/bpf-next/drivers/platform/x86/adv_swbutton.c

Source group: `group-003079-ce21db3eafdb`
Grouped report: `Docs/researches/groups/group-003079-ce21db3eafdb_research.md`

## `sources/bpf-next/drivers/platform/x86/adv_swbutton.c`
- Purpose: simple ACPI software-button driver for Advantech hardware exposing one input key.
- Key symbols/config: HID `AHC0310`; ACPI notify events `0x85`/`0x86` map to `KEY_PROG1` press/release; per-device state is `struct adv_swbutton` with `input_dev` plus physical path buffer.
- Dependencies/integration: allocates an input device with `devm_input_allocate_device()`, installs an ACPI notify handler in probe, enables wakeup with `device_init_wakeup()`, and matches through `button_device_ids[]`.
- Risks/study notes: only one key and two notify values are supported; unsupported events are debug-only; remove path only unregisters the notify handler because devm handles input/device memory lifetime.
