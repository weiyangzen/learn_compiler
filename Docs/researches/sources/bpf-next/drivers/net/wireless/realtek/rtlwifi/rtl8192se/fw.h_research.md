# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/fw.h

Source group: `group-002871-330fefea2817`
Grouped report: `Docs/researches/groups/group-002871-330fefea2817_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/fw.h`
- Purpose: firmware ABI definitions for the SE chipset.
- Important symbols/configuration: firmware buffer sizes, `fw_priv`, `fw_hdr`, `rt_firmware`, H2C payload structs, H2C command enums, and the `FW_CMD_IO_*` macros for the register-backed firmware command map.
- Dependencies: consumed by `fw.c`, `phy.c`, and DM code using firmware commands.
- Integration role: formalizes the in-memory firmware image format and the runtime H2C/control protocol.
- Risks: many structures are layout-sensitive and implicitly wire-format-facing; size constants are large fixed buffers, so misuse has high memory and safety impact.
- Study notes: `fw_priv` is embedded inside the firmware header and patched before DMEM download; that is the main customization hook visible here.
