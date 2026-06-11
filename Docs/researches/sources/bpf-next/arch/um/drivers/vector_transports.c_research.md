# Research: sources/bpf-next/arch/um/drivers/vector_transports.c

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/drivers/vector_transports.c`
Purpose: transport-specific header build/verify logic for vector networking. It supports GRE, L2TPv3, raw/tap/hybrid virtio-net headers, and a BESS-like no-header mode.

Important symbols/configuration: transport state structs `uml_gre_data` and `uml_l2tpv3_data`; header builders/verifiers (`*_form_header`, `*_verify_header`); transport setup functions `build_*_transport_data()`; top-level `build_transport_data()` dispatches from the parsed `transport=` option.

Dependencies/integration: consumed by `vector_kern.c`; relies on helper accessors from `vector_user.h` and virtio-net header conversion helpers.

Risks/study notes: `build_gre_transport_data()` assigns `td->sequence = false` even though `sequence` is declared `uint32_t`; that appears to be a typo for `has_sequence` and deserves scrutiny. The raw/tap/hybrid paths opportunistically enable virtio net headers and offloads, so runtime capability probing materially changes feature flags and packet ABI.
