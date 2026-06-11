# Research: sources/bpf-next/net/nfc/digital.h

Source group: `group-004118-95e2571b4dd5`
Grouped report: `Docs/researches/groups/group-004118-95e2571b4dd5_research.md`

## `sources/bpf-next/net/nfc/digital.h`
Private interface for the NFC digital protocol stack. It defines protocol constants, CRC helpers, command wrappers, and the cross-file function prototypes used by `digital_core.c`, `digital_dep.c`, and `digital_technology.c`.

Important symbols: command type constants (`DIGITAL_CMD_*`), framing/CRC related constants, `struct digital_data_exch`, `digital_send_cmd()`, initiator/target helper entry points, and inline CRC wrapper functions for A/B/F/no-CRC cases. `DIGITAL_DRV_CAPS_IN_CRC()` and `DIGITAL_DRV_CAPS_TG_CRC()` abstract whether hardware handles CRC.

Dependencies/integration: includes both `<net/nfc/nfc.h>` and `<net/nfc/digital.h>`, plus CRC libraries selected by Kconfig. The header is the glue contract among the digital implementation units and the driver-facing digital API.

Risks/study notes: many protocol semantics are encoded as macros rather than enums, so misreading bit meanings is easy. CRC helper selection is a recurring branch throughout the implementation and directly affects frame formatting.
