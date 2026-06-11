# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9462_2p1_initvals.h

Source group: `group-002758-5cf7791e5a06`
Grouped report: `Docs/researches/groups/group-002758-5cf7791e5a06_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9462_2p1_initvals.h`
- Purpose: AR9462 2.1 revision delta header. Like AR9331 1.2, it mostly aliases 2.0 content and overrides only a few tables.
- Important symbols/configuration:
  - Nearly all major blocks are macro-forwarded to 2.0: radio/baseband core, radio postambles, RX-gain tables, TX-gain tables, fast clock, PCIe PHY, and specialized mix/XLNA tables.
  - Local overrides are small and focused: `ar9462_2p1_mac_core`, `ar9462_2p1_baseband_postamble`, and `ar9462_2p1_soc_preamble`.
  - The notable explicit deltas visible here are `0x00008344` in `mac_core` and `0x000040a4` in `soc_preamble`.
- Dependencies: entirely dependent on `ar9462_2p0_initvals.h` symbol surface, plus whatever that file itself aliases.
- Integration role: supplies stable revision-specific symbol names while minimizing duplicated data for 2.1 silicon.
- Risks:
  - Alias-heavy structure makes it easy to miss that most 2.1 behavior is inherited, not locally defined.
  - Small overridden rows can have outsized hardware effects; reviewers need targeted diff discipline.
- Study notes: treat this file as a delta manifest. The main task is comparing its three local tables against the 2.0 equivalents and verifying which revision hooks stay inherited.
