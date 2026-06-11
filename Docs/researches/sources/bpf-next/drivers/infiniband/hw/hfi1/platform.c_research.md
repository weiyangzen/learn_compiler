# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/platform.c

Source group: `group-001983-37dc663a66a9`
Grouped report: `Docs/researches/groups/group-001983-37dc663a66a9_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/platform.c`
- Purpose: loads platform configuration and applies cable/port-specific SerDes tuning, including integrated scratch-register decode, EEPROM/firmware fallback, QSFP policy checks, and 8051 configuration writes.
- Important symbols/config: `get_platform_config()` prefers integrated scratch fields or EEPROM, then falls back to firmware file `hfi1_platform.dat`; `validate_scratch_checksum()` verifies the integrated bitmap checksum; `tune_serdes()` is the top-level orchestration and communicates success via `ppd->driver_link_ready`. The tuning helpers apply QSFP TX enable, power qualification, bitrate qualification, CDR/EQ/RX amplitude settings, and TX preset/channel-loss parameters.
- Dependencies/integration: uses firmware loading, EEPROM access, QSFP cache/I2C helpers, platform-config field decoding, and 8051 config helpers (`read_8051_config`, `load_8051_config`). It updates `hfi1_pportdata` fields such as `port_type`, attenuation presets, and `offline_disabled_reason`, which downstream link bring-up code relies on.
- Risks: a lot of hardware policy is encoded via table lookups plus hard-coded QSFP byte offsets. Several helper paths ignore or only log write failures, so tuning may degrade without a hard stop. `tune_serdes()` does not return status directly; callers must inspect `driver_link_ready`, which is easy to miss.
- Study notes: separate the two layers mentally: platform-config acquisition (`get_platform_config`) and runtime media tuning (`tune_serdes`). For QSFP cases, the code distinguishes passive copper, active cables, variable ports, and fixed backplanes using `port_type` plus QSFP technology bytes.
