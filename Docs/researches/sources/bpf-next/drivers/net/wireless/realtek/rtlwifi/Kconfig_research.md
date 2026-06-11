# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/Kconfig

Source group: `group-002858-7d9cb47c08cc`
Grouped report: `Docs/researches/groups/group-002858-7d9cb47c08cc_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/Kconfig`
- Purpose: Kconfig entrypoint for the separate `rtlwifi` mac80211 driver family, exposing PCI/USB Realtek device selections and common subcomponents.
- Important configuration: `RTL_CARDS` gates the whole family; individual drivers (`RTL8192CE`, `RTL8723BE`, `RTL8821AE`, `RTL8192CU`, etc.) select shared layers like `RTLWIFI`, `RTLWIFI_PCI`, `RTLWIFI_USB`, `RTL8192C_COMMON`, `RTL8723_COMMON`, and `RTLBTCOEXIST`.
- Dependencies: top-level dependency is `MAC80211 && (PCI || USB)`. Individual drivers narrow to `depends on PCI` or `depends on USB`.
- Integration role: encodes which shared code is built and when coexistence/common-code subtrees are pulled in.
- Risks: configuration matrix is selective; Bluetooth coexistence only exists for some PCI-era chips here, and this file does not mention `rtl8xxxu`, so these are parallel Realtek driver stacks rather than one unified stack.
- Study notes: follow `select` chains to understand build composition; `RTLWIFI_DEBUG` defaults to `y`, which affects debug capability rather than functionality.
