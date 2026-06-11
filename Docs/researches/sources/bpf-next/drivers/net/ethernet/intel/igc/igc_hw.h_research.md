# Research: sources/bpf-next/drivers/net/ethernet/intel/igc/igc_hw.h

Source group: `group-002516-4187c1a56e67`
Grouped report: `Docs/researches/groups/group-002516-4187c1a56e67_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_hw.h`
- Purpose: core hardware model header defining device IDs, operation tables, hardware sub-structures, and stats layout.
- Important symbols/configuration: PCI device IDs for i225/i226 variants; operation vtables `igc_mac_operations`, `igc_nvm_operations`, `igc_phy_operations`; central `struct igc_hw` aggregating MAC/FC/NVM/PHY/bus/dev-spec state; `struct igc_hw_stats` enumerates MAC counters collected by the driver.
- Dependencies: includes the lower-level register/define/MAC/PHY/NVM headers plus kernel net/types headers. `extern const struct igc_info igc_base_info` indicates per-device initialization elsewhere.
- Integration role: this is the shared internal ABI across the driver’s MAC/PHY/NVM layers. Most C files dereference `hw->...ops` and fields from here.
- Risks/study notes: function-pointer-heavy design means behavior is device-family dependent and not obvious from call sites alone. `dev_spec` is a union with only `_base` visible here, suggesting family-specific extensions live elsewhere. Stats layout is part of the ethtool export contract via offset-based reads.
