# Research: sources/bpf-next/include/uapi/linux/ethtool.h

Source group: `group-003869-f5816dcce4f5`
Grouped report: `Docs/researches/groups/group-003869-f5816dcce4f5_research.md`

## `sources/bpf-next/include/uapi/linux/ethtool.h`
- Massive legacy ioctl-based networking UAPI covering link settings, driver info, WOL, registers/EEPROM, EEE, coalescing, rings/channels, pause, stats/strings, timestamping, RX flow steering/RSS, module power/FW flash, FEC, per-queue ops, and many enums/constants; major structs include deprecated `ethtool_cmd`, current `ethtool_link_settings`, `ethtool_drvinfo`, `ethtool_coalesce`, `ethtool_rxfh`, `ethtool_rxnfc`, `ethtool_gfeatures`, and `ethtool_ts_info`.
- The header is explicitly ABI-conscious about 32/64-bit layout and reserved fields; key study points are the migration from `GSET/SSET` to `GLINKSETTINGS/SLINKSETTINGS`, the exploding link-mode bit index space, numerous flex-array payloads and pointer-carrying structs, and the mix of deprecated macros with current interfaces that userspace must select carefully.
