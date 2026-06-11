# Research: sources/bpf-next/drivers/mfd/macsmc.c

Source group: `group-002291-51cc664c6011`
Grouped report: `Docs/researches/groups/group-002291-51cc664c6011_research.md`

## `sources/bpf-next/drivers/mfd/macsmc.c`
Purpose: Apple SMC MFD driver built on Apple RTKit, providing shared key-value access, notification handling, and child devices for input/power/gpio/hwmon/reboot/rtc.

Important symbols/configuration:
- Message protocol fields are packed into 64-bit RTKit messages via `SMC_MSG`, `SMC_SIZE`, `SMC_WSIZE`, `SMC_ID`, `SMC_DATA`.
- `apple_smc_cmd_locked()` is the synchronous command engine with completion wait and message ID validation.
- `apple_smc_rw_locked()` handles read/write/RW key operations, using shared SRAM for payloads larger than 4 bytes.
- Exported APIs: `apple_smc_read`, `apple_smc_write`, `apple_smc_rw`, `apple_smc_get_key_by_index`, `apple_smc_get_key_info`, `apple_smc_enter_atomic`, `apple_smc_write_atomic`.
- RTKit callbacks manage shared-memory setup, boot completion, command replies, crash notification, and async event dispatch.

Dependencies/integration:
- Depends on RTKit, notifier chains, platform resources, MFD.
- Probe maps SRAM resource index 1, boots RTKit, initializes the SMC endpoint, reads key count via `SMC_KEY(#KEY)`, enables notifications, then registers children.
- Child list mixes unconditional and OF-filtered cells.

Risks:
- Correctness depends on mailbox protocol sequencing and shared SRAM bounds checking.
- Atomic-mode writes poll RTKit manually with spinlock protection; misuse outside shutdown/reboot paths would be fragile.
- The file references helper macros/functions like `apple_smc_read_u32` and `apple_smc_write_flag` defined elsewhere.
- `SMC_KEY(#KEY)` is unusual syntax and depends on macro behavior in headers not shown.

Study notes:
- This file is both transport layer and API surface for Apple SMC consumers.
- Notification delivery is intentionally split: early receive path handles replies/boot, worker-thread path handles async notifications.
