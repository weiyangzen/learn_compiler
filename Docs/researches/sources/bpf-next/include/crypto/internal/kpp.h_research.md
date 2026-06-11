# Research: sources/bpf-next/include/crypto/internal/kpp.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/internal/kpp.h`
Internal KPP template/spawn support around public `crypto_kpp`: `kpp_instance`, `crypto_kpp_spawn`, DMA-aware ctx helpers, registration, and spawn lifecycle functions. It integrates template-created key agreement algorithms with the generic crypto core. Risks are instance-layout assumptions and key-size/request-size dependent callers; compare with the public `include/crypto/kpp.h` for full request semantics.
