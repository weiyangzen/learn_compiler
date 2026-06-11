# Research: sources/bpf-next/tools/testing/selftests/arm64/fp/kernel-test.c

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/fp/kernel-test.c`
- Purpose: stresses kernel-mode FP usage by repeatedly hashing data through AF_ALG drivers implemented with arm64 FP/SIMD instructions.
- Important symbols/config: `drivers[]` whitelist of interesting hash backends; `create_socket()` parses `/proc/crypto`, binds AF_ALG hash socket, and sets up zero-copy pipe/splice path; `compute_digest()` loops `vmsplice` + `splice` + `recv`.
- Dependencies: AF_ALG (`linux/if_alg.h`), `/proc/crypto`, signals, and optionally `fpsimd-test` fallback.
- Integration role: one of the `fp-stress` workers, specifically aimed at kernel save/restore around in-kernel crypto code.
- Risks/study notes: `/proc/crypto` parsing is brittle but acceptable for test code; fallback path execs `./fpsimd-test`; the chosen backend list bakes in current arm64 driver names and can age.
