# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/rtl8723b_hal.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtl8723b_hal.h`
- Purpose/role: central 8723B chip header aggregating HAL submodules. It defines firmware header structures (`struct rt_firmware`, `struct rt_firmware_hdr`), DMA/page sizing, efuse sizes, C2H event IDs, package types, and prototypes for firmware download/reset, efuse parsing, beacon init, C2H handling, and chip register/default-value helpers.
- Risks/study: this is the main chip-integration contract; many constants are hardware limits rather than tunables. `struct rt_firmware_hdr` is explicitly byte-order sensitive, so packing/field order must remain stable.
