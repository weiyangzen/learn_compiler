# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723com/phy_common.h

Source group: `group-002875-bf5a8cbc4e45`
Grouped report: `Docs/researches/groups/group-002875-bf5a8cbc4e45_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723com/phy_common.h`
- Purpose: public interface for shared 8723 PHY helpers and software-channel command building.
- Important symbols/config: `enum swchnlcmd_id`, `struct swchnlcmd`, prototypes for BB/RF access, channel-command assembly, IQK, ADDA/MAC save-restore, and PI-mode control. `RT_CANNOT_IO(hw)` is defined here as `false`.
- Dependencies/integration: included by chip-local PHY/RF code and common firmware/calibration paths.
- Risks/study notes: because `RT_CANNOT_IO` is a compile-time false macro, callers get no runtime I/O gating from this layer. The command enum includes a typo-like `CMDID_SET_TXPOWEROWER_LEVEL`, worth recognizing when tracing generated channel-switch tables.
