# Research: sources/bpf-next/drivers/net/wireless/ath/carl9170/phy.h

Source group: `group-002765-ef76bcabe055`
Grouped report: `Docs/researches/groups/group-002765-ef76bcabe055_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/carl9170/phy.h`
- Purpose: PHY register map and bitfield definitions used by `phy.c` and some debug/noise logic.
- It defines the PHY base region and hundreds of field masks for turbo mode, timing, AGC, CCA/noise, RF control, IQ calibration, power control, radar detection, chain masks, spur masks, CCK/OFDM settings, and per-chain channel-specific windows.
- `SET_VAL`/`GET_VAL` from `hw.h` combine with these masks to patch EEPROM-derived values into default register images in `phy.c`.
- Integration role: `carl9170_get_noisefloor()` reads `AR9170_PHY_REG_CCA`, `AR9170_PHY_REG_CH2_CCA`, `AR9170_PHY_REG_EXT_CCA`, and `AR9170_PHY_REG_CH2_EXT_CCA`; channel setup touches many other registers defined here.
- ABI relevance: register offsets and mask positions are hardware ABI. Any mismatch here corrupts RF programming, power control, or radar/noise interpretation.
- Risk/study note: one macro appears malformed in the visible text: `AR9170_PHY_REG_CAL_MEAS_1(_i)` contains `0x0414 \ +`, which would be worth confirming in the real source because it looks like a line-continuation formatting issue or typo.
