# Research: sources/bpf-next/drivers/net/dsa/mxl862xx/mxl862xx-api.h

Source group: `group-002372-3662a40d7cab`
Grouped report: `Docs/researches/groups/group-002372-3662a40d7cab_research.md`

## `sources/bpf-next/drivers/net/dsa/mxl862xx/mxl862xx-api.h`
- **Purpose:** Firmware/host API schema for MxL862xx command payloads.
- **Key symbols:** Many `__packed` structs with explicit little-endian fields (`__le16/__le32/__le64`) for MAC table, bridge, bridge-port, QoS meter, extended VLAN, VLAN filter, special-tag, STP, firmware-version, and RMON operations; enums define protocol values and bitmasks.
- **Dependencies/integration:** This header is the ABI contract consumed by `mxl862xx_api_wrap()` callers; `linux/if_ether.h` and `linux/bits.h` support MAC sizes and bit macros.
- **Risks:** Structure packing and endianness are critical; any field layout drift breaks firmware interoperability. The API surface is large, so unsupported firmware versions are a likely integration hazard.
- **Study notes:** Read as a wire-format definition, not a normal in-kernel data model. The comments are unusually strong and likely derived from vendor documentation/SDK semantics.
