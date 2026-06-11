# Research: sources/bpf-next/crypto/crypto_engine.c

Source group: `group-000970-ab7d76703d5e`
Grouped report: `Docs/researches/groups/group-000970-ab7d76703d5e_research.md`

## `sources/bpf-next/crypto/crypto_engine.c`
- Generic hardware crypto engine framework: owns a software queue, kthread worker, request pump, request transfer/finalize helpers for AEAD/ahash/akcipher/kpp/skcipher, and registration helpers for engine-backed algorithms. `crypto_pump_requests()` drives `do_one_request()` callbacks from the algorithm’s embedded `crypto_engine_op`, with optional retry support and backlog notification.
- Integration is for hardware drivers that want common queueing and scheduling instead of hand-rolled async handling. Risks/study notes: stopping the engine polls with sleeps and may fail `-EBUSY`, retry-versus-no-retry changes request ownership semantics materially, and `crypto_finalize_request()` must be paired correctly by drivers to avoid wedging `cur_req` or the pump.
