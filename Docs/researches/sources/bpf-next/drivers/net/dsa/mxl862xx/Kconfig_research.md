# Research: sources/bpf-next/drivers/net/dsa/mxl862xx/Kconfig

Source group: `group-002372-3662a40d7cab`
Grouped report: `Docs/researches/groups/group-002372-3662a40d7cab_research.md`

## `sources/bpf-next/drivers/net/dsa/mxl862xx/Kconfig`
- **Purpose:** Build-time enablement for the MaxLinear MxL862xx DSA driver.
- **Key symbols/config:** `CONFIG_NET_DSA_MXL862` tristate, depends on `NET_DSA`, selects `CRC16` and `NET_DSA_TAG_MXL_862XX`.
- **Dependencies/integration:** Pulls in the tagging driver automatically and documents the supported switch variants.
- **Risks:** Driver support is gated entirely on this symbol; `CRC16` selection matches payload integrity logic visible in `mxl862xx-host.c`.
- **Study notes:** Confirms the driver expects a dedicated DSA tag format and CRC-enabled host protocol.
