# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-agn-hw.h

Source group: `group-002808-583f02a2503c`
Grouped report: `Docs/researches/groups/group-002808-583f02a2503c_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-agn-hw.h`
- Pure hardware-constant header for older AGN/DVM-era memory windows, retry defaults, TX power limits, EEPROM/OTP sizes, and queue counts. It also provides RTC instruction/data ranges for AGN and “60” families.
- Used during firmware image validation/loading and low-level legacy hardware handling. Risks/study points: these constants are intentionally hardware-only and older-generation-specific; `iwl-drv.c` uses the RTC bounds when placing v1/v2 firmware sections, so mismatched use outside legacy paths would be incorrect.
