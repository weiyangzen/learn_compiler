# Research: sources/bpf-next/include/crypto/algapi.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/crypto/algapi.h`
Purpose: low-level crypto algorithm registration/template/spawn/queue infrastructure used by algorithm implementations, not end users. Key symbols/config: registration functions for algs/templates/instances, `crypto_instance`, `crypto_template`, `crypto_spawn`, `crypto_queue`, attribute helpers, DMA/context alignment helpers, inherited-flag logic, notification API, and backlog helpers. Dependencies/integration: central glue for composed algorithms, module autoloading (`MODULE_ALIAS_CRYPTO`), and async request queueing. Risks/study notes: instance/spawn lifecycle has pre- vs post-registration states encoded in unions/flags, and alignment helpers distinguish ordinary tfm context alignment from DMA-safe alignment.
