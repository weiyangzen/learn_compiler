# Research: sources/bpf-next/drivers/net/wireless/virtual/Makefile

Source group: `group-002918-f0ccc77e2b64`
Grouped report: `Docs/researches/groups/group-002918-f0ccc77e2b64_research.md`

## `sources/bpf-next/drivers/net/wireless/virtual/Makefile`
- Purpose: build glue for the virtual wireless subtree.
- Important symbols/configuration:
  - `obj-$(CONFIG_MAC80211_HWSIM) += mac80211_hwsim.o`
  - `obj-$(CONFIG_VIRT_WIFI) += virt_wifi.o`
- Dependencies:
  - Directly tied to the Kconfig symbols from `virtual/Kconfig`.
- Integration role:
  - Maps enabled config options to object files in the kernel build system.
- Risks:
  - Very low; correctness depends on Kconfig symbol names matching the object assignments.
- Study notes:
  - This confirms the subtree layout: one object per config option, no composite library or conditional subdirectories visible here.
