# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/t4fw_version.h

Source group: `group-002438-87dee1e001f4`
Grouped report: `Docs/researches/groups/group-002438-87dee1e001f4_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/t4fw_version.h`

Purpose: build-time firmware version policy for T4/T5/T6 chips.

Important symbols/configuration:
- Current expected firmware versions: `T4FW_VERSION_*`, `T5FW_VERSION_*`, `T6FW_VERSION_*`.
- Minimum acceptable versions: `T4FW_MIN_VERSION_*`, `T5FW_MIN_VERSION_*`, `T6FW_MIN_VERSION_*`.

Dependencies:
- Pure macro header; no code or external symbols.

Integration role:
- Likely consumed by compatibility checks in common driver code when comparing adapter firmware revisions against supported baselines.

Risks:
- Static constants can drift from actual firmware/API requirements.
- T5/T6 minimums are all zero here, so any real enforcement must come from other logic or newer policy elsewhere.

Study notes:
- Distinguish “target/current” version from “minimum supported” version.
- Version packing/unpacking is defined in `t4fw_api.h` via `FW_HDR_FW_VER_*`.
