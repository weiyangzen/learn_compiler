# Research: sources/bpf-next/drivers/firmware/turris-mox-rwtm.c

Source group: `group-001300-a4f02277fedc`
Grouped report: `Docs/researches/groups/group-001300-a4f02277fedc_research.md`

## `sources/bpf-next/drivers/firmware/turris-mox-rwtm.c`
- Purpose: firmware driver for the Turris MOX rWTM mailbox. It exposes manufacturing data through sysfs, hardware RNG through `hwrng`, and optionally an ECDSA signing key backed by firmware.
- Important symbols: `struct mox_rwtm` holds the mailbox client, coherent DMA buffer, completion, board info, and optional public key. `mox_rwtm_exec()` sends one mailbox command and decodes status via `mox_get_status()`. `mox_get_board_info()` decodes serial/version/RAM/MAC fields. Under `CONFIG_TURRIS_MOX_RWTM_KEYCTL`, `mox_rwtm_sign()` and `mox_register_signing_key()` convert the firmware’s 521-bit ECC word format into binary key/signature blobs.
- Dependencies/integration: depends on Armada 37xx rWTM mailbox ABI structs, coherent DMA, `hw_random`, sysfs, and optional `turris-signing-key` keyctl support. Probe allocates the DMA buffer, requests the mailbox, fetches board info/public key, checks RNG support, registers HWRNG, and creates a compatibility symlink under `/sys/firmware`.
- Risks/study notes: visible code never reinitializes `cmd_done` before a new command, while RX drops replies if `completion_done()` is already true; as shown, that makes the completion lifecycle look fragile after the first command. All commands serialize through one mutex and one DMA buffer, so throughput is intentionally single-flight. ECC helpers are byte-order/bit-width sensitive and rely on firmware’s 521-bit representation.
