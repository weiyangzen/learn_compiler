# Research: sources/bpf-next/net/bluetooth/mgmt_config.h

Source group: `group-004036-4877eefddf33`
Grouped report: `Docs/researches/groups/group-004036-4877eefddf33_research.md`

## `sources/bpf-next/net/bluetooth/mgmt_config.h`
Purpose: local header exposing the mgmt config command handlers.

Important symbols/configuration:
- Declares `read_def_system_config`, `set_def_system_config`, `read_def_runtime_config`, `set_def_runtime_config`.

Dependencies/integration:
- Intended for inclusion by Bluetooth mgmt dispatch code elsewhere in the subsystem.
- Relies on external definitions of `struct sock`, `struct hci_dev`, and `u16`.

Risks:
- No include guards are visible in this snippet; likely relies on include discipline or upstream conventions.
- Header only provides prototypes, so opcode-to-handler mapping is external and must remain consistent.

Study notes:
- This file is purely interface surface for `mgmt_config.c`.
