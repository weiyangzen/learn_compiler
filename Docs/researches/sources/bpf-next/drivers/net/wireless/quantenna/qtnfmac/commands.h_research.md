# Research: sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/commands.h

Source group: `group-002848-501025ab324e`
Grouped report: `Docs/researches/groups/group-002848-501025ab324e_research.md`

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/commands.h`
This header exposes the command API used by the rest of the driver: firmware init/deinit, MAC/HW info fetches, interface management, AP/STA operations, scan/connect, regulatory, channel, power, WoWLAN, and OWE update entry points. It ties Linux wireless abstractions (`nl80211`, `cfg80211_*`, `station_info`, `survey_info`) to the driver’s `qtnf_bus`, `qtnf_wmac`, and `qtnf_vif` objects. Integration-wise it is the public control-plane contract for this module set; study note: some declarations here are not implemented in the provided `commands.c` excerpt, so treat the header as a wider surface than this subset shows.
