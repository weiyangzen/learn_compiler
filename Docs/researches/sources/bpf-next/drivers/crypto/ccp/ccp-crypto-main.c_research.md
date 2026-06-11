# Research: sources/bpf-next/drivers/crypto/ccp/ccp-crypto-main.c

Source group: `group-001229-cbda9783449b`
Grouped report: `Docs/researches/groups/group-001229-cbda9783449b_research.md`

## `sources/bpf-next/drivers/crypto/ccp/ccp-crypto-main.c`
Purpose: crypto-module entry point plus global request ordering layer across CCP hardware queues. Important symbols: disable module params, algorithm registration/unregistration lists, `struct ccp_crypto_queue`, `struct ccp_crypto_cmd`, `ccp_crypto_enqueue_request()`, `ccp_crypto_complete()`. Dependencies: crypto API internals, base CCP enqueue API (`ccp_enqueue_cmd()`), per-algorithm registration helpers. Integration role: ensures per-`tfm` request ordering even when hardware has multiple queues by keeping a software queue and only submitting the next command for a `tfm` after prior completion. Risks/study notes: ordering/backlog logic is subtle; queue max is hard-coded to 100; completions may convert `-EBUSY` into an initial `-EINPROGRESS` callback before final completion.
