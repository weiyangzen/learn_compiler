# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/Makefile

Source group: `group-002728-4d038dc4c265`
Grouped report: `Docs/researches/groups/group-002728-4d038dc4c265_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/Makefile`
- Purpose: object composition for ath11k core and its optional feature/bus modules.
- Important symbols/configuration:
  - Core module: `obj-$(CONFIG_ATH11K) += ath11k.o`.
  - Base object list in `ath11k-y` includes core datapath/control-plane pieces such as `core.o`, `wmi.o`, `mac.o`, `qmi.o`, `dp*.o`, `fw.o`, `p2p.o`, plus hardware/bus-adjacent files like `pcic.o`.
  - Feature-gated additions:
    - `ATH11K_DEBUGFS` -> `debugfs*.o`
    - `NL80211_TESTMODE` -> `testmode.o`
    - `ATH11K_TRACING` -> `trace.o`
    - `THERMAL` -> `thermal.o`
    - `ATH11K_SPECTRAL` -> `spectral.o`
    - `PM` -> `wow.o`
    - `DEV_COREDUMP` -> `coredump.o`
    - `ATH11K_CFR` -> `cfr.o`
  - Separate bus modules:
    - `ath11k_ahb.o` from `ahb.o`
    - `ath11k_pci.o` from `mhi.o pci.o`
  - Special build flag: `CFLAGS_trace.o := -I$(src)` for tracing include discovery.
- Dependencies/integration:
  - Mirrors the Kconfig feature matrix directly.
  - Shows `wow.o` as PM-conditional for ath11k, aligning with the ath10k WOW organization seen elsewhere.
  - Splitting `ath11k`, `ath11k_ahb`, and `ath11k_pci` indicates a shared core plus transport-specific frontends.
- Risks:
  - The base `ath11k-y` set is large and tightly coupled; object ordering changes can expose hidden link dependencies.
  - `pcic.o` being part of the base core while PCI also has a separate module suggests bus abstractions are not fully isolated.
- Study notes:
  - This is the quickest file for seeing subsystem boundaries: control (`wmi.o`, `htc.o`, `qmi.o`), datapath (`dp*.o`), feature add-ons (`spectral.o`, `cfr.o`, `wow.o`), and bus wrappers (`ahb.o`, `pci.o`, `mhi.o`).
