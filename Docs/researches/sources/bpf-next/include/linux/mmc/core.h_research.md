# Research: sources/bpf-next/include/linux/mmc/core.h

Source group: `group-003787-b120cf0863d3`
Grouped report: `Docs/researches/groups/group-003787-b120cf0863d3_research.md`

## `sources/bpf-next/include/linux/mmc/core.h`
- Purpose: transport/request-layer MMC core types representing commands, data payloads, UHS-II packets, and whole requests.
- Important symbols/config:
  - `struct uhs2_command` holds native UHS-II header/arg/payload/response metadata.
  - `struct mmc_command` models one command: opcode/arg/response/flags, retries, error, busy timeout, linked `mmc_data`, linked request, and optional SDUC extended address / UHS-II command.
  - Response and command flag macros define native and SPI response types (`MMC_RSP_*`, `MMC_RSP_SPI_*`) and command classes (`MMC_CMD_*`).
  - `struct mmc_data` models data phase: timeouts, block size/count, address, flags (`MMC_DATA_*`), SG list, and host cookie.
  - `struct mmc_request` groups SBC/CMD/DATA/STOP plus completions, done callback, recovery notifier, CQE/crypto context, and an embedded `uhs2_cmd`.
  - Prototypes: `mmc_wait_for_req()`, `mmc_wait_for_cmd()`, reset helpers, timeout calculation.
- Dependencies/integration:
  - Used by host drivers (`mmc_host_ops.request*`), core scheduling, block driver request translation, CQE, and crypto.
- Risks:
  - Response flag composition directly drives controller behavior; mismatched `MMC_RSP_*` settings can mis-parse hardware responses.
  - `mmc_request` ownership/completion sequencing is cross-layer and error-sensitive.
  - UHS-II and SDUC extensions add optional fields that legacy callers may ignore.
- Study notes:
  - This is the protocol-agnostic execution container layer; pair it with opcode/bit definitions in `mmc.h`, `sd.h`, and `sdio.h`.
