# Research: sources/bpf-next/include/crypto/mldsa.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/mldsa.h`
Public verifier-only API for ML-DSA post-quantum signatures. It defines parameter-set enum values, fixed public-key/signature sizes, `mldsa_verify()`, and a unit-test-only helper behind `CONFIG_CRYPTO_LIB_MLDSA_KUNIT_TEST`. Integration role is a narrow verification library; risks are malformed-length handling (`-EBADMSG`) and config-dependent test surface.
