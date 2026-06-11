# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep/octep_config.h

Source group: `group-002530-c44c38491521`
Grouped report: `Docs/researches/groups/group-002530-c44c38491521_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep/octep_config.h`
- Purpose: centralizes Octeon EP queue/default tuning constants, accessor macros, and the configuration structs stored in `struct octep_config`.
- Important symbols/configuration: descriptor counts (`OCTEP_IQ_MAX_DESCRIPTORS`, `OCTEP_OQ_MAX_DESCRIPTORS`), RX buffer sizing via `SKB_WITH_OVERHEAD(PAGE_SIZE)`, interrupt thresholds, heartbeat defaults, and the `CFG_GET_*` macro layer.
- Dependencies/integration: consumed heavily by both PF backend files and higher-level driver code through `oct->conf`; struct members cover IQ/OQ geometry, PF rings, SR-IOV, MSI-X, control mailbox base, and firmware capabilities.
- Risks: macro indirection hides true field access and locks in specific data layout; some defaults are hardware assumptions rather than negotiated values, notably fixed instruction size and minimum watermark.
- Study notes: this file is the best summary of which operational knobs are runtime-configured versus compile-time fixed.
