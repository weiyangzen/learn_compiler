# Research: sources/bpf-next/net/bridge/netfilter/ebt_stp.c

Source group: `group-004041-8e26d7953114`
Grouped report: `Docs/researches/groups/group-004041-8e26d7953114_research.md`

## `sources/bpf-next/net/bridge/netfilter/ebt_stp.c`
Purpose: legacy ebtables match for STP BPDUs, including config-BPDU field ranges and masked bridge IDs/MACs.

Important symbols/configuration: `ebt_stp_mt()` checks the canonical LLC header and optional BPDU type; `ebt_filter_config()` handles many config-PDU fields via `EBT_STP_*` flags; `ebt_stp_mt_check()` ensures the rule is constrained to STP destination MAC unless running through nft compat.

Dependencies and integration: xtables match `"stp"`; depends on STP address constants and UAPI `ebt_stp.h`.

Risks: parser is intentionally specialized to config BPDUs and the expected LLC prefix; the check function’s requirement on destination MAC is part of its safety model.

Study notes: this match treats STP as a very specific link-layer protocol shape, not a generic LLC payload.
