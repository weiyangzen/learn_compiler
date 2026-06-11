# Research: sources/bpf-next/crypto/Makefile

Source group: `group-000968-168301b0aeb6`
Grouped report: `Docs/researches/groups/group-000968-168301b0aeb6_research.md`

## `sources/bpf-next/crypto/Makefile`
Build manifest for the crypto core and generic algorithms. It maps Kconfig symbols to object composition, including framework types (`crypto_algapi.o`, `crypto_skcipher.o`, `crypto_hash.o`, `cryptomgr.o`) and concrete algorithms/templates.

Important build wiring includes generated ASN.1 object dependencies for RSA/ECDSA/ECRDSA, conditional BPF integration (`bpf_crypto_skcipher.o` only when `CONFIG_BPF_SYSCALL=y`), and arch-tuned AEGIS NEON flags. `CONTEXT_ANALYSIS := y` is a local make variable visible here but its consumer is not shown in this prompt.

Integration role: this is where the Kconfig surface becomes linkable code. It ties together generic implementations, template modules, async helpers, AF_ALG frontends, RNG pieces, and subdirectories like `async_tx/`, `asymmetric_keys/`, and `krb5/`.

Risks/study notes: several objects depend on exact compiler flags (`wp512`, `serpent`, `jitterentropy`, AEGIS NEON) for correctness or performance. The AEGIS ARM/ARM64 blocks are sensitive to toolchain and register allocation assumptions. Generated ASN.1 headers are hard dependencies for the public-key objects.
