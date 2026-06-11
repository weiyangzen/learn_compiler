# Research: sources/bpf-next/net/netlabel/netlabel_mgmt.h

Source group: `group-004117-5f127be64d0f`
Grouped report: `Docs/researches/groups/group-004117-5f127be64d0f_research.md`

## `sources/bpf-next/net/netlabel/netlabel_mgmt.h`
- Purpose: header documenting the management Netlink ABI and exposing the management family init function plus protocol-count global.
- Important symbols: command enums `NLBL_MGMT_C_*`, attribute enums `NLBL_MGMT_A_*`, `NLBL_MGMT_A_MAX`, `netlbl_mgmt_genl_init()`, `extern atomic_t netlabel_mgmt_protocount`.
- Dependencies: `net/netlabel.h`, `linux/atomic.h`.
- Integration role: shared ABI contract for `netlabel_mgmt.c` and any code that inspects the configured-protocol counter.
- Risks: comments describe selector payload structure but the actual validation/serialization rules live in `netlabel_mgmt.c`; CALIPSO-specific DOI attribute `NLBL_MGMT_A_CLPDOI` only matters under IPv6-enabled builds.
- Study notes: this file frames management as domain mapping administration, distinct from protocol DOI definition management.
