# Research: sources/bpf-next/include/crypto/krb5.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/krb5.h`
Kernel-facing Kerberos v5 crypto API and type tables. It defines wire-format enctype/cksum constants, `krb5_enctype`, buffer sizing helpers, AEAD/shash preparation, MIC/encrypt/decrypt entry points, and PRF+/KDF support. Integration role is mapping Kerberos protocol identifiers to kernel crypto primitives; risks are protocol ABI correctness, buffer offset calculations, and tight coupling to enctype-specific profile callbacks.
