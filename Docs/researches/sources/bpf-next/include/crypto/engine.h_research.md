# Research: sources/bpf-next/include/crypto/engine.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/crypto/engine.h`
Purpose: crypto-engine abstraction for queuing hardware-backed requests behind a common scheduler/worker model. Key symbols/config: `crypto_engine_op`, engine-specialized alg wrappers for AEAD/AHASH/AKCIPHER/KPP/SKCIPHER, request transfer/finalize helpers, engine lifecycle functions, and batch register/unregister APIs. Dependencies/integration: hardware drivers wrap their algorithm structs in these engine types and hand requests to a `crypto_engine`. Risks/study notes: request completion must flow through the matching `crypto_finalize_*()` helper, and queue/retry behavior is hidden in the engine object rather than the alg implementations.
