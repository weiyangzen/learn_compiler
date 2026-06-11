# Research: sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_phc.c

Source group: `group-002385-5752d34e8874`
Grouped report: `Docs/researches/groups/group-002385-5752d34e8874_research.md`

## `sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_phc.c`
- Purpose: ENA PTP hardware clock support wrapper around device-specific `ena_com` PHC APIs and kernel PTP registration.
- Important symbols: stubbed unsupported ops (`ena_phc_adjtime`, `ena_phc_adjfine`, `ena_phc_settime64`, `ena_phc_feature_enable`), implemented timestamp read path `ena_phc_gettimex64()`, registration helpers `ena_phc_register()` / `ena_phc_unregister()`, and lifecycle functions `ena_phc_init()` / `ena_phc_destroy()`.
- Dependencies: uses `ena_netdev.h`, `ena_phc.h`, `ena_devlink.h`, PCI/PTP kernel APIs, and `ena_com_phc_*` functions.
- Integration role: hooks PHC capability into ENA init/reset flows and ethtool timestamp reporting. It also coordinates with devlink/kernel policy by disabling PHC exposure when init fails or capability is absent.
- Risks: functionality is read-only; PHC stays registered during reset to preserve kernel PHC index, so reset-state handling must remain correct; `gettimex64` serializes device reads with a spinlock and system timestamp capture.
- Study notes: this file is intentionally narrow. The main thing to understand is the gating path: device support, kernel enablement, `ena_com` init/config, then `ptp_clock_register()`.
