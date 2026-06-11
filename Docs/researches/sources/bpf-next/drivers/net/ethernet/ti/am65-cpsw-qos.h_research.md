# Research: sources/bpf-next/drivers/net/ethernet/ti/am65-cpsw-qos.h

Source group: `group-002665-50a5d90eb45c`
Grouped report: `Docs/researches/groups/group-002665-50a5d90eb45c_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/am65-cpsw-qos.h`
- Purpose: QoS register definitions, per-port QoS state structs, and optional API surface for the QoS submodule.
- Important symbols/config:
  `struct am65_cpsw_qos` stores EST admin/oper schedules, link state, mqprio config, IET config, and ALE rate-limit cookies.
  Macros define register offsets and bitfields for IET, EST, fetch RAM, FIFO status, and shapers.
  The header provides `#if IS_ENABLED(CONFIG_TI_AM65_CPSW_QOS)` stubs so core code can compile without QoS support.
- Dependencies/integration:
  Included by `am65-cpsw-nuss.h`; functions here are invoked by NUSS datapath and phylink paths.
- Risks:
  The header contains duplicated register/bitfield macro blocks; values appear consistent in the visible text, but duplication raises maintenance risk and makes auditing harder.
  ABI-wise, the exported function set is configuration-dependent, so callers rely on stub semantics when QoS is off.
- Study notes:
  Treat this as the hardware contract for the QoS module. The EST/IET register bit definitions here explain the magic values written in `am65-cpsw-qos.c`.
