# Research: sources/bpf-next/drivers/infiniband/hw/erdma/erdma_cm.h

Source group: `group-001978-0f6dd19c8e30`
Grouped report: `Docs/researches/groups/group-001978-0f6dd19c8e30_research.md`

## `sources/bpf-next/drivers/infiniband/hw/erdma/erdma_cm.h`
This header defines the iWARP CM protocol/state model shared by `erdma_cm.c` and QP code. Important contents are MPA constants and frame structs (`mpa_rr`, `erdma_mpa_ext`, `erdma_mpa_info`), CEP state/work enums, timeout macros, `struct erdma_cep`, and helpers like `sk_to_cep()`. Its integration role is to formalize the socket-to-CEP association and MPA handshake state machine; main risks are the raw `sk_user_data` cast and fixed timeout/private-data assumptions.
