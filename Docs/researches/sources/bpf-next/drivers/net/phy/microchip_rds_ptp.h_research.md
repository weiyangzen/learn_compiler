# Research: sources/bpf-next/drivers/net/phy/microchip_rds_ptp.h

Source group: `group-002697-22c5d80705b2`
Grouped report: `Docs/researches/groups/group-002697-22c5d80705b2_research.md`

## `sources/bpf-next/drivers/net/phy/microchip_rds_ptp.h`
- Purpose: register map, bit definitions, sizes, helper macros, and public data structures/API for the Microchip RDS PTP block.
- Important symbols: `MCHP_RDS_PTP_CMD_CTL*`, LTC read/write/adjust registers, parser/timestamp enable registers, FIFO/status bits, perout target/reload registers, `MCHP_RDS_PTP_1PPM_FORMAT`, `MCHP_RDS_PTP_MAX_ADJ`, `MCHP_RDS_PTP_BUFFER_TIME`, and `struct mchp_rds_ptp_clock`.
- Dependencies: pulls in kernel PTP, net timestamping, MII, and PHY headers; conditionally exposes real or stubbed probe/interrupt APIs under `CONFIG_MICROCHIP_PHY_RDS_PTP`.
- Integration role: shared contract between `microchip_rds_ptp.c` and parent PHY drivers such as `microchip_t1.c`; `struct mchp_rds_ptp_clock` embeds both `ptp_clock_info` and `mii_timestamper`, so it is the bridge between PHC and PHY timestamping interfaces.
- Risks: `MCHP_RDS_PTP_GEN_CFG_LTC_EVT_MASK` targets bits 11:8 while `MCHP_RDS_PTP_GEN_CFG_LTC_EVT_SET(value)` shifts by 4, so mask/set macros are internally inconsistent in visible code; the header exposes many raw register constants with minimal semantic grouping, so misuse is easy.
- Study notes: `port_base_addr`, `clk_base_addr`, and `mmd` are the addressing parameters that let the same logic target different PHY instances/blocks.
