# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/phy_common.h

Source group: `group-002867-134cb7c3da8b`
Grouped report: `Docs/researches/groups/group-002867-134cb7c3da8b_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/phy_common.h`
Purpose: shared PHY constants, locking helpers, and exported PHY function declarations.

Important symbols/configuration: IQK/calibration constants, `RX_INDEX_MAPPING_NUM`, inline lock helpers for shared CCK/PageA access and PCI RF serialization, and APIs for RF register access, TX power programming, IQK reset, IO pause/resume, and MAC/PHY mode config.

Dependencies/integration: included by DM, RF, and PCI-variant code. The lock helpers gate behavior by interface type and interface index.

Risks/study notes: the comments explicitly note sparse/context-balance concerns, which explains why inline helpers are also redeclared. Locking behavior differs between USB and PCI paths.
