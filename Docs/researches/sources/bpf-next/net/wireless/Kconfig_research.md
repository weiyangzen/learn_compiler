# Research: sources/bpf-next/net/wireless/Kconfig

Source group: `group-004154-685cc84cfc00`
Grouped report: `Docs/researches/groups/group-004154-685cc84cfc00_research.md`

## `sources/bpf-next/net/wireless/Kconfig`
- Purpose: cfg80211/wireless configuration surface for build-time feature selection.
- Important symbols/config: top-level `CFG80211`, legacy WEXT knobs (`WEXT_CORE/PROC/PRIV`, `CFG80211_WEXT`), certification/regdb options (`CFG80211_CERTIFICATION_ONUS`, `CFG80211_REQUIRE_SIGNED_REGDB`, `CFG80211_USE_KERNEL_REGDB_KEYS`, `CFG80211_EXTRA_REGDB_KEYDIR`), regulatory relaxations, debugfs, CRDA, default powersave, and `CFG80211_KUNIT_TEST`.
- Dependencies: many options key off `EXPERT`, `DEBUG_FS`, `PROC_FS`, `KUNIT`, and `CFG80211_CERTIFICATION_ONUS`; `CFG80211` selects `FW_LOADER`, `CRC32`, and conditionally `CRYPTO_SHA256`.
- Integration role: controls which source files and code paths from `net/wireless` compile, including test objects and generated cert support.
- Risks: certification/regulatory options materially affect compliance behavior; enabling relaxation features without matching userspace/driver support is explicitly warned against.
- Study notes: this file is essential context for understanding why some code is wrapped in `#ifdef CONFIG_CFG80211_*`.
