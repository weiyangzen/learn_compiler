# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/drv_types.h

Source group: `group-003348-be905d548318`
Grouped report: `Docs/researches/groups/group-003348-be905d548318_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/drv_types.h`
- Purpose: central umbrella header that assembles the driver’s type system and declares `registry_priv`, `dvobj_priv`, `adapter`, and key helper macros.
- Important symbols: `struct registry_priv`, `struct dvobj_priv`, `struct adapter`, `RTW_CANNOT_{IO,RX,TX}`, `GET_PRIMARY_ADAPTER`, `adapter_to_dvobj`, `adapter_to_pwrctl`.
- Dependencies/integration: almost every HAL/C core file includes this; it wires together MLME, xmit/recv, power control, SDIO data, and netdev-facing state.
- Risks/study notes: very high coupling and compile-time fan-in; global adapter state mixes hardware, threading, netdev, and policy fields, making lifecycle ordering critical.
