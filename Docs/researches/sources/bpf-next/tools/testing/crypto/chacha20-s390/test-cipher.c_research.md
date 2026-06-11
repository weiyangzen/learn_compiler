# Research: sources/bpf-next/tools/testing/crypto/chacha20-s390/test-cipher.c

Source group: `group-004569-eebda0898614`
Grouped report: `Docs/researches/groups/group-004569-eebda0898614_research.md`

## `sources/bpf-next/tools/testing/crypto/chacha20-s390/test-cipher.c`
- Purpose: kernel module that compares generic skcipher, s390-native skcipher, and `chacha_crypt_arch()` library behavior/performance.
- Important symbols: module params `size` and `debug`, `test_skcipher()`, `test_lib_chacha()`, `test_skcipher_encdec()`, `struct skcipher_def`.
- Dependencies: kernel crypto APIs, ChaCha library helpers, vmalloc/vzalloc, random input generation, kernel timing via `ktime_get_ns()`.
- Integration role: architecture-specific validation/benchmark shim for ChaCha20 on s390.
- Risks: module init always returns `-1`, so load reports failure even on success path; lots of includes are broader than used; timing and logs are informational, not rigorous benchmarking.
- Study notes: checks both decrypt correctness and ciphertext equality between implementations; library path uses fixed key/IV and 20 rounds.
