# Research: sources/bpf-next/crypto/algif_aead.c

Source group: `group-000968-168301b0aeb6`
Grouped report: `Docs/researches/groups/group-000968-168301b0aeb6_research.md`

## `sources/bpf-next/crypto/algif_aead.c`
PF_ALG userspace frontend for AEAD transforms. It maps the AF_ALG TX/RX scatterlist infrastructure to AEAD request construction, including AAD passthrough copying, tag sizing, sync/AIO execution, and no-key child-socket behavior.

Important symbols: `aead_sendmsg()`, `_aead_recvmsg()`, `aead_recvmsg()`, `aead_check_key()`, `aead_accept_parent[_nokey]()`, and the registered `algif_type_aead`. The request path uses `aead_request_set_ad()` and preserves AAD in the destination buffer before crypto processing.

Dependencies include `af_alg.c` helpers, AEAD core APIs, scatterwalk copying, and socket state shared between parent/accepted sockets. Integration role: exposes configured AEAD algorithms through `PF_ALG` type `"aead"`.

Risks/study notes: minimum-data validation is security-sensitive for decrypt because the tag must already be present in TX data. Output truncation logic adjusts how much TX data is consumed when user buffers are smaller than the full result. Only one async request can be in flight through the shared AF_ALG context rules.
