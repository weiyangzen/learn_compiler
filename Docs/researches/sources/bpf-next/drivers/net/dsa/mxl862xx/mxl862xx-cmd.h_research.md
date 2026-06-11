# Research: sources/bpf-next/drivers/net/dsa/mxl862xx/mxl862xx-cmd.h

Source group: `group-002372-3662a40d7cab`
Grouped report: `Docs/researches/groups/group-002372-3662a40d7cab_research.md`

## `sources/bpf-next/drivers/net/dsa/mxl862xx/mxl862xx-cmd.h`
- **Purpose:** Numeric command ID map for the MxL862xx firmware mailbox protocol.
- **Key symbols:** MMD register window constants, command “magic” base ranges, and fully composed opcodes such as `MXL862XX_MAC_TABLEENTRYADD`, `MXL862XX_EXTENDEDVLAN_SET`, `SYS_MISC_FW_VERSION`.
- **Dependencies/integration:** Used with `mxl862xx_api_wrap()` / `mxl862xx_issue_cmd()` to identify firmware operations.
- **Risks:** Command IDs are firmware ABI; mismatch with the actual firmware image would fail silently as generic I/O or command errors.
- **Study notes:** Pair this file with `mxl862xx-api.h`: one defines payload layouts, the other defines the operation numbers.
