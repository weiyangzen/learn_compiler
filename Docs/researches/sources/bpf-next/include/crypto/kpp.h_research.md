# Research: sources/bpf-next/include/crypto/kpp.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/kpp.h`
Public KPP API defining `kpp_request`, `crypto_kpp`, `kpp_alg`, allocation/free helpers, request setup, packed `kpp_secret`, and operations for set-secret, public-key generation, and shared-secret computation. It depends on generic async crypto and scatterlists; integration role is the consumer-facing Diffie-Hellman/ECDH-style API. Risks are output buffer sizing (`dst_len` is in/out), key-packet format being algorithm-specific, and async callback/lifetime handling.
