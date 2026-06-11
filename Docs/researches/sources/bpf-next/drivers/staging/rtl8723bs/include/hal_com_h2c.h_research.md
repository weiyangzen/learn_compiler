# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/hal_com_h2c.h

Source group: `group-003348-be905d548318`
Grouped report: `Docs/researches/groups/group-003348-be905d548318_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/hal_com_h2c.h`
- Purpose: small H2C ABI header for fixed command lengths and reserved-page location payload structure.
- Important symbols: `H2C_*_LEN` constants and `struct rsvdpage_loc`.
- Dependencies/integration: firmware-power/media/rate-control command builders in HAL code rely on these lengths to match firmware expectations.
- Risks/study notes: these constants are firmware ABI, so any mismatch with actual firmware layout would break command parsing.
