# Research: sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/bus.h

Source group: `group-002847-d808875440a5`
Grouped report: `Docs/researches/groups/group-002847-d808875440a5_research.md`

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/bus.h`
- Purpose: shared bus abstraction for qtnfmac; defines firmware state machine, frame metadata, bus ops, and `struct qtnf_bus`.
- Important symbols: `enum qtnf_fw_state`, `struct qtnf_frame_meta_info`, `struct qtnf_bus_ops`, `struct qtnf_bus`, wrappers like `qtnf_bus_preinit`, `qtnf_bus_data_tx`, `qtnf_bus_lock`.
- Dependencies/integration: sits between transport-specific code and common core/cfg80211 layers; references `trans.h` and `core.h`.
- Risks/study notes: flexible-array `bus_priv[]` indicates per-bus private embedding; state helpers `qtnf_fw_is_up/attached` are central when reasoning about async recovery paths.
