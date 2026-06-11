# Research: sources/bpf-next/drivers/input/misc/wistron_btns.c

Source group: `group-002024-e0afc5f2fded`
Grouped report: `Docs/researches/groups/group-002024-e0afc5f2fded_research.md`

## `sources/bpf-next/drivers/input/misc/wistron_btns.c`
Legacy Wistron laptop hotkey driver built around calling vendor BIOS routines through mapped firmware code/data regions, plus DMI-selected sparse keymaps and optional LED/Wi-Fi/Bluetooth state control. Important areas are BIOS mapping/call helpers (`map_bios()`, `call_bios()`, `bios_*`), extensive DMI/keymap tables, `poll_bios()` queue draining via CMOS, `handle_key()`, and LED class devices for mail/Wi-Fi indicators. Dependencies are x86 low-level MMIO/CMOS access, DMI, sparse-keymap, platform-device self-registration, and firmware behavior. Integration role is heavy platform glue; this file is high-risk because it mixes firmware calls, polling, global mutable state, and machine-specific tables, so correctness is almost entirely empirical.
