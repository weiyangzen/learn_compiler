# Research: sources/bpf-next/include/crypto/utils.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/utils.h`
Generic crypto utility helpers for XOR and constant-time memory comparison. `crypto_xor()` / `crypto_xor_cpy()` have fast unaligned constant-size paths guarded by `CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS`; `crypto_memneq()` wraps a noinline constant-time core. Integration role is cross-algorithm helper reuse; risks are mainly around assuming constant-time behavior only for equality testing, not ordering.
