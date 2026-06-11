# Research: sources/bpf-next/tools/testing/selftests/sgx/sigstruct.c

Source group: `group-004667-dc6403455824`
Grouped report: `Docs/researches/groups/group-004667-dc6403455824_research.md`

## `sources/bpf-next/tools/testing/selftests/sgx/sigstruct.c`
Purpose: computes enclave measurement (`MRENCLAVE`) and builds/signs `sgx_sigstruct` using the embedded RSA key and OpenSSL. Important symbols: `encl_measure()`, `calc_q1q2()`, `mrenclave_ecreate/eadd/eextend`, `gen_sign_key()`, and `struct sgx_sigstruct_payload`. Dependencies/integration: depends on `sign_key.S` embedded key material, OpenSSL BN/RSA/EVP/SHA APIs, and segment metadata prepared by `load.c`. Risks: OpenSSL API deprecations are explicitly ignored; crypto byte-order handling is manual (`reverse_bytes`), so mistakes here would yield subtly invalid sigstructs. Study notes: this is a faithful software-side reconstruction of SGX measurement/signature material, not just a serializer.
