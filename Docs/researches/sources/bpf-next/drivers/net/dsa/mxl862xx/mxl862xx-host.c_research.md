# Research: sources/bpf-next/drivers/net/dsa/mxl862xx/mxl862xx-host.c

Source group: `group-002372-3662a40d7cab`
Grouped report: `Docs/researches/groups/group-002372-3662a40d7cab_research.md`

## `sources/bpf-next/drivers/net/dsa/mxl862xx/mxl862xx-host.c`
- **Purpose:** MDIO-host transport for the MxL862xx firmware command interface, including CRC-protected command issuance, payload transfer, reset, and CRC fault handling.
- **Key symbols:** `mxl862xx_crc6_*()` encode/verify the control/length header format; `mxl862xx_issue_cmd()` sends one firmware command and validates header CRC; `mxl862xx_api_wrap()` transfers payload data plus CRC16, optionally batching through `SET_DATA`/`GET_DATA` commands and optimizing zero-filled payloads with `RST_DATA`; `mxl862xx_crc_err_work_fn()` forcibly shuts down CPU conduits on CRC faults.
- **Dependencies/integration:** Uses C45 vendor MDIO registers, the driver-private `struct mxl862xx_priv`, `crc16`, `readx_poll_timeout`, workqueues, DSA CPU-port iteration, and command IDs/payload schemas defined elsewhere.
- **Risks:** Transport correctness depends on two CRC layers: CRC-6 for control/length and CRC-16 for payload. Errors are collapsed to `-EIO`, so firmware-specific failure detail is mostly lost. The CRC fault path is intentionally drastic and closes all conduits.
- **Study notes:** This is the most ABI-sensitive file in the MxL862xx subset. The detailed comments explain the packed header encoding and odd-byte payload/CRC placement; those are the core behaviors to preserve.
