# Research: sources/bpf-next/drivers/crypto/gemini/sl3516-ce-core.c

Source group: `group-001233-702daade05e1`
Grouped report: `Docs/researches/groups/group-001233-702daade05e1_research.md`

## `sources/bpf-next/drivers/crypto/gemini/sl3516-ce-core.c`
Device/core layer for SL3516: it allocates coherent TX/RX/control descriptors, programs DMA rings, runs tasks (`sl3516_ce_run_task()`), services the IRQ, registers algorithms/RNG, and owns PM/runtime lifecycle plus debugfs stats. Key symbols include descriptor helpers (`sl3516_ce_desc_init`, `get_desc_tx`, `get_desc_rx`), DMA starters, the `ce_algs` table registering `"ecb(aes)"` through `crypto_engine_register_skcipher()`, and probe/remove/PM code. Dependencies are platform IRQ/clock/reset/PM frameworks, crypto engine, the RNG sidecar, and the descriptor/control definitions in `sl3516-ce.h`; this file is the orchestrator that turns prepared request metadata into hardware execution. Risks are descriptor-ring pressure and serialized execution: `MAXDESC` is small, `wait_for_completion_interruptible_timeout()` is the only completion gate, and the driver appears to process work as a single in-flight task rather than deep queueing.
