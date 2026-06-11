# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/hw.h

Source group: `group-002762-2abde67ff459`
Grouped report: `Docs/researches/groups/group-002762-2abde67ff459_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/hw.h`
Purpose: primary hardware-facing interface/definition header for ath9k. It defines device IDs, register access macros, capability flags, key structs (`ath_hw`, `ath9k_channel`, `ath9k_hw_capabilities`, `ath9k_ops_config`), callback tables, and exported hardware API prototypes.

- Important symbols/config:
  - Register abstraction macros: `REG_READ`, `REG_WRITE`, `REG_RMW`, `ENABLE_REGWRITE_BUFFER`, `REGWRITE_BUFFER_FLUSH`, `ENABLE_REG_RMW_BUFFER`, `REG_RMW_BUFFER_FLUSH`.
  - Capability bits: `enum ath9k_hw_caps`.
  - Power and channel enums/macros: `enum ath9k_power_mode`, channel flag bits and `IS_CHAN_*` helpers.
  - Core objects: `struct ath_hw`, `struct ath_bus_ops`, `struct ath9k_hw_version`, `struct ath9k_hw_cal_data`, `struct ath9k_ops_config`, `struct ath_hw_ops`, `struct ath_hw_private_ops`.
  - Device IDs and chipset constants define the revision taxonomy used throughout `hw.c`.

- Dependencies/integration:
  - Includes subordinate headers for MAC/PHY/reg/ANI/calibration/EEPROM/BT coexistence and regulatory support.
  - The `ath_hw` struct is the shared state nucleus used by both common hardware code and the HTC driver wrapper.

- Integration role:
  - Encodes the boundary between bus-specific register access and generic hardware logic.
  - Makes the same `ath_hw` core usable for both direct-register buses and the HTC-over-WMI USB transport by swapping in different `reg_ops`/`bus_ops`.

- Risks/study notes:
  - `struct ath_hw` is large and highly stateful; many fields are mutated across reset/power/channel paths, so lifecycle assumptions matter.
  - The register macros are not mere convenience: on HTC they invoke firmware-mediated RPCs, which changes latency and batching semantics substantially.
  - `enum ath9k_hw_caps` has compile-time feature masking for some bits (`MCI`, `RTT`, BT ant-div), so visible capability values depend on kernel config as well as hardware.
