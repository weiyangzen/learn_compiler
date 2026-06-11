# Research: sources/bpf-next/drivers/input/keyboard/adp5520-keys.c

Source group: `group-002017-656efd325c30`
Grouped report: `Docs/researches/groups/group-002017-656efd325c30_research.md`

## `sources/bpf-next/drivers/input/keyboard/adp5520-keys.c`
- Purpose: keypad driver for ADP5520 PMICs, implemented as a platform child of the ADP5520 MFD.
- Important symbols: `struct adp5520_keys`; `adp5520_keys_notifier()` consumes ADP5520 keypad press/release events via the MFD notifier chain; `adp5520_keys_report_event()` maps a bitmask to `input_report_key()` calls.
- Configuration/protocol: requires platform data (`struct adp5520_keys_platform_data`) containing row/column masks, keymap, and repeat policy. Hardware event bits are read from `ADP5520_KP_INT_STAT_*` and `ADP5520_KR_INT_STAT_*`.
- Dependencies/integration: depends on `linux/mfd/adp5520.h` helper functions like `adp5520_read()`, `adp5520_set_bits()`, and notifier registration. Registers one input device and configures PMIC GPIO/keypad routing.
- Risks: not firmware-described; hard dependency on correct platform data; reads/writes to the parent device are only lightly error-checked, and double-read clearing semantics are protocol-critical.
- Study notes: this driver is mostly a notifier adapter from MFD interrupts into the input subsystem.
