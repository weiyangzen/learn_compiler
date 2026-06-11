# Research: sources/bpf-next/drivers/nvmem/qfprom.c

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvmem/qfprom.c`
Purpose: Qualcomm QFPROM provider supporting corrected-data reads, optional raw reads, keepout masking, DT cell alignment fixups, and controlled fuse blowing on supported SoCs.

Important symbols: `qfprom_reg_read()` chooses corrected vs raw window depending on module parameter `read_raw_data`; `qfprom_fixup_dt_cell_info()` aligns DT cells to 32-bit words and adjusts bit offsets; `qfprom_reg_write()` enables high-voltage/clock/power-domain state, writes whole words only, and polls blow status. SoC-compatible data supplies keepout regions, while QFPROM hardware version selects blow timing/voltage parameters.

Dependencies/integration: MMIO resources for corrected/raw/config/security spaces, optional regulator and clock, runtime PM, genpd performance state, and the NVMEM core keepout facility.

Risks/study notes: write support is only enabled when all required resources exist and the detected QFPROM version has known blow parameters. Keepouts hide sensitive ranges at the core level. Reading allows byte requests, writing enforces 4-byte alignment and size locally.
