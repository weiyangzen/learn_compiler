# Research: sources/bpf-next/drivers/net/wireless/ath/wcn36xx/hal.h

Source group: `group-002767-97b2f1961065`
Grouped report: `Docs/researches/groups/group-002767-97b2f1961065_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wcn36xx/hal.h`
- Purpose: the driver/firmware wire-format header. It defines the HAL protocol version, message IDs, config IDs, enums, and packed request/response structures exchanged over the WCN SMD control channel.
- Important symbols/config: `WCN36XX_HAL_VER_*` version macros; `enum wcn36xx_hal_host_msg_type` for all message opcodes; the large `WCN36XX_HAL_CFG_*` namespace for TLV configuration items; `struct wcn36xx_hal_msg_header` as the common 4-byte header plus length; many `__packed` structs for scan, BSS/STA config, key install/remove, BA, stats, power save, WoWLAN, offloads, thermal mitigation, and feature-cap exchange (`struct wcn36xx_hal_feat_caps_msg`, `WCN36XX_HAL_CAPS_SIZE`).
- ABI/data model: this header carries both legacy and V1/VHT-capable variants (`*_params_v1`, `*_req_msg_v1`) for STA/BSS configuration, showing the protocol evolved while preserving compatibility. It also defines bitfield-heavy MAC header/layout structs and many variable-length payload conventions documented in comments.
- Dependencies/integration: used implicitly by all `wcn36xx_smd_*` helpers referenced from `main.c` and `pmc.c`. `main.c` also directly depends on enums like `phy_chan_bond_state`, `sta_rate_mode`, scan limits, rate indices, cipher enums, and feature-cap bitmap sizing.
- Risks/study notes: this file is highly ABI-sensitive. Packed structs, bitfields, enum widths, endianness conditionals (`ANI_LITTLE_BIT_ENDIAN`), and flexible/variable-length tails all need exact host/firmware agreement. There is visible protocol drift handling in comments and duplicate definitions such as `WCN36XX_HAL_CFG_ENABLE_DYNAMIC_RA_START_RATE` being defined twice, which is a maintenance smell. Some message structs are not explicitly `__packed`, so any raw transport of those layouts depends on compiler/architecture assumptions.
