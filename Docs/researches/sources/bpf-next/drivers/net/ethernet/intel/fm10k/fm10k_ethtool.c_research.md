# Research: sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_ethtool.c

Source group: `group-002483-4dcf9f3d49f1`
Grouped report: `Docs/researches/groups/group-002483-4dcf9f3d49f1_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_ethtool.c`
- Purpose: fm10k ethtool implementation covering stats, register dumps, ring sizing, interrupt moderation, RSS configuration, self-tests, channels, pause settings, and driver info.
- Important symbols: string/stat descriptor tables (`struct fm10k_stats` and `fm10k_gstrings_*` arrays); stats readers `fm10k_get_ethtool_stats`; register dump helpers `fm10k_get_reg_q`, `fm10k_get_reg_vsi`, `fm10k_get_regs`; mutable controls such as `fm10k_set_ringparam`, `fm10k_set_coalesce`, `fm10k_set_rssh_fields`, `fm10k_set_rssh`, `fm10k_set_channels`; installer `fm10k_set_ethtool_ops`.
- Dependencies: ethtool APIs, fm10k MMIO helpers, queue/resource setup/teardown routines, mailbox test helpers, RSS constants/registers, and interface state bits for reset serialization.
- Integration role: this is the main operational tuning/inspection surface for administrators; it both reports software/hardware state and directly reconfigures queueing, RSS hash policy, RETA keys, ring sizes, and interrupt coalescing.
- Risks: `fm10k_set_ringparam` performs live resource replacement under the `__FM10K_RESETTING` bit, temporarily bringing the device down; failures are handled carefully, but it is one of the most stateful mutation paths in the subset.
- Another risk: enabling UDP RSS via `fm10k_set_rssh_fields` deliberately warns about fragmented packet reordering; this is a user-visible behavior tradeoff, not just a tuning knob.
- Study notes: the stats-string abstraction is worth noting because the same metadata drives both string export and typed value extraction. The register dump layout also documents major PF/VF hardware blocks.
