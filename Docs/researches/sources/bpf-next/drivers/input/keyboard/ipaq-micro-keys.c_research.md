# Research: sources/bpf-next/drivers/input/keyboard/ipaq-micro-keys.c

Source group: `group-002019-b4d48174d74e`
Grouped report: `Docs/researches/groups/group-002019-b4d48174d74e_research.md`

## `sources/bpf-next/drivers/input/keyboard/ipaq-micro-keys.c`
- Purpose: input frontend for the iPAQ Atmel microcontroller key subdevice.
- Important symbols/config: static `micro_keycodes[]` maps 9 microcontroller key IDs; callback `micro_key_receive()` decodes `msg[0]` high bit as press state and low 7 bits as key index; open/close just attach/detach callbacks on the parent `ipaq_micro`.
- Dependencies/integration: depends on parent MFD driver exposing `struct ipaq_micro` with `lock`, `key`, and `key_data`; uses devm-managed input allocation and PM resume reattachment.
- Risks/study notes: message length is ignored; correctness assumes parent transport always delivers at least one byte and stable key numbering; this driver does not validate parent capability beyond `dev_get_drvdata()`.
