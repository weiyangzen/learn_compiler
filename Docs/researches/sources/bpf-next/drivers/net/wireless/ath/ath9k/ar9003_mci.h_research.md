# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_mci.h

Source group: `group-002757-0263cfbacc03`
Grouped report: `Docs/researches/groups/group-002757-0263cfbacc03_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_mci.h`
- Purpose: protocol/configuration header for AR9003 MCI coexistence, defining message headers, GPM payload layout, BT/WLAN state enums, config bitfields, and public API prototypes.
- Important symbols/configuration: `ATH_MCI_CONFIG_*` controls coexistence features such as concurrent TX, observation GPIOs, calibration disable, OSLA, AIC, antenna architecture, and debug. `enum mci_message_header`, `enum mci_gpm_subtype`, and `enum mci_gpm_coex_opcode` define the on-wire protocol. Macros like `MCI_GPM_TYPE`, `MCI_GPM_OPCODE`, `MCI_GPM_SET_CAL_TYPE`, and `MCI_GPM_SET_TYPE_OPCODE` encode/decode GPM payload bytes.
- Dependencies: relies on kernel bit macros and ath9k core types such as `struct ath_hw`, `struct ath9k_channel`, and `struct ath9k_hw_cal_data`. Under `CONFIG_ATH9K_BTCOEX_SUPPORT` it exposes the real MCI API; otherwise it provides inline stubs.
- Integration role: this is the contract between the MCI implementation and the rest of ath9k. It also acts as a feature gate: when BT coexistence is disabled at build time, callers get no-op behavior instead of linking the full implementation.
- Risks: the `enum mci_state_type` is broader than the visible `ar9003_mci_state()` switch in `ar9003_mci.c`, so some state queries/actions may currently devolve to default behavior; the build-time stub API can materially change semantics; payload accessors are byte-offset based, so alignment and endianness assumptions matter.
- Study notes: treat this as the protocol map for reading `ar9003_mci.c`; the most useful anchors are the config bits, `MCI_ANT_ARCH_PA_LNA_SHARED()`, and the GPM byte offsets.
