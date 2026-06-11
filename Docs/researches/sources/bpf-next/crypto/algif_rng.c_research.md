# Research: sources/bpf-next/crypto/algif_rng.c

Source group: `group-000968-168301b0aeb6`
Grouped report: `Docs/researches/groups/group-000968-168301b0aeb6_research.md`

## `sources/bpf-next/crypto/algif_rng.c`
PF_ALG userspace frontend for RNG algorithms. It supports ordinary `recvmsg()` generation, optional additional-input test mode, and optional entropy injection for CAVP-style testing.

Important symbols: `rng_bind()`, `rng_recvmsg()`, `rng_test_sendmsg()/recvmsg()`, `rng_setkey()` (seed/reset), `rng_setentropy()`, and `rng_accept_parent()`. Parent context owns the RNG and optional entropy buffer; child context references the same RNG state.

Dependencies include `crypto/rng.h`, AF_ALG socket plumbing, capability checks, and `CONFIG_CRYPTO_USER_API_RNG_CAVP` for the testing extensions.

Risks/study notes: generated output is capped to `MAXSIZE` 128 per call in this file. Test-mode entropy/additional-data features are privileged or config-gated and materially change socket ops. Child sockets share RNG state rather than cloning it.
