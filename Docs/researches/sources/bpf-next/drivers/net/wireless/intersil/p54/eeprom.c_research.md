# Research: sources/bpf-next/drivers/net/wireless/intersil/p54/eeprom.c

Source group: `group-002823-179c04333f3c`
Grouped report: `Docs/researches/groups/group-002823-179c04333f3c_research.md`

## `sources/bpf-next/drivers/net/wireless/intersil/p54/eeprom.c`
Purpose: Prism54 EEPROM/PDA parser plus channel/rate/regulatory calibration synthesis. Important symbols: parsers for PDR blocks (`p54_parse_eeprom()`), calibration database conversion (`p54_convert_rev0/rev1()`, `p54_convert_output_limits()`, `p54_convert_db()`), RSSI DB handling (`p54_parse_rssical()`, `p54_rssi_find()`), channel list/band generation (`p54_generate_channel_lists()`), and EEPROM download wrapper (`p54_read_eeprom()`). Integration role: converts opaque firmware EEPROM records into mac80211-visible bands/channels, per-channel power limits, IQ/PA calibration, MAC address, regulatory hints, diversity capabilities, and RSSI conversion tables stored in `p54_common`. Risks/study notes: parser is defensive but complex; malformed lengths, unsupported revision IDs, missing required PDRs, or CRC failure abort initialization, and memory ownership is spread across multiple derived allocations that must stay consistent.
