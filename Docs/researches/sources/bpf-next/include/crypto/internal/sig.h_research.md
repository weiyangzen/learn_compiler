# Research: sources/bpf-next/include/crypto/internal/sig.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/internal/sig.h`
Internal public-key signature template header. It defines `sig_instance`, `crypto_sig_spawn`, registration/grab/drop helpers, and instance context accessors for the public `sig_alg` API. Risks are standard template-instance ABI/layout issues; study this together with `include/crypto/sig.h` to see where templates sit relative to direct sign/verify consumers.
