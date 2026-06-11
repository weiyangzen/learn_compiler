# Research: sources/bpf-next/drivers/bluetooth/btmrvl_drv.h

Source group: `group-001072-834cdd0698b2`
Grouped report: `Docs/researches/groups/group-001072-834cdd0698b2_research.md`

## `sources/bpf-next/drivers/bluetooth/btmrvl_drv.h`
Purpose: shared definitions for the Marvell Bluetooth driver family, including device/adapter/private state, vendor command/event IDs, and exported helper prototypes.

Important symbols/configuration:
- Transport framing limits: `BTM_HEADER_LEN`, `BTM_UPLD_SIZE`.
- State enums/constants for PS/HS flows (`BT_PS_*`, `HS_*`, `PS_*`) and wait timeouts.
- Core structs:
  - `btmrvl_device` holds controller-facing configuration/flags.
  - `btmrvl_adapter` holds runtime queues, PS/HS state, wait queues, and suspend state.
  - `btmrvl_private` binds everything with transport callbacks and driver lock.
- Vendor command/event opcodes define the firmware protocol used by `btmrvl_main.c`.

Dependencies:
- kthread, skbuff, interrupt/IO/platform/PM headers, Bluetooth core types.

Integration role:
- Shared contract between `btmrvl_main.c`, `btmrvl_debugfs.c`, and transport-specific code such as SDIO.
- Function pointers in `btmrvl_private` let the core logic stay transport-agnostic for send/wakeup/interrupt processing.

Risks:
- Driver behavior is heavily stateful; many booleans and small integers encode protocol state, so ordering bugs are plausible.
- This header exposes raw firmware protocol constants with little abstraction, making misuse easy in transport code.

Study notes:
- Read this before `btmrvl_main.c`; it defines almost every state machine variable seen there.
- `sendcmdflag`, `cmd_complete`, `ps_state`, and `hs_state` are the key handshake fields.
