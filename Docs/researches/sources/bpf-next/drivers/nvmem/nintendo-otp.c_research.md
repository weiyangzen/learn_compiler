# Research: sources/bpf-next/drivers/nvmem/nintendo-otp.c

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvmem/nintendo-otp.c`
Purpose: read-only OTP provider for Nintendo Wii and Wii U.

Important symbols: `nintendo_otp_reg_read()` converts byte offsets to bank/address commands, writes big-endian `OTP_READ | bank | addr` to `HW_OTPCMD`, and reads 32-bit big-endian data. Match data selects provider name and number of banks.

Dependencies/integration: OF platform driver, MMIO accessors, root-only NVMEM provider.

Risks/study notes: controller protocol is banked and command-driven, not linear MMIO data. Endianness is explicitly big-endian on both command and data paths.
