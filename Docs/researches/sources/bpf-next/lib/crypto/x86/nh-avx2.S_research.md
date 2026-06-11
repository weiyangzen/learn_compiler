# Research: sources/bpf-next/lib/crypto/x86/nh-avx2.S

Source group: `group-003966-7dfcc1f38a3b`
Grouped report: `Docs/researches/groups/group-003966-7dfcc1f38a3b_research.md`

## `sources/bpf-next/lib/crypto/x86/nh-avx2.S`
- Purpose: AVX2 implementation of the NH universal hash over four passes.
- Important symbols: macro `_nh_2xstride`; function `nh_avx2`; accumulators `PASS0_SUMS`..`PASS3_SUMS`.
- Dependencies/configuration: AVX2, 64-byte main loop unrolling, assumption from comment that `message_len % 16 == 0`.
- Integration role: chosen by `x86/nh.h` for sufficiently large messages on AVX2-capable CPUs; computes all NH passes in parallel and writes four 64-bit little-endian sums.
- Risks/study notes: final horizontal reduction is vector-lane-heavy and easy to break during refactors. The last partial stride path zeroes upper halves by using XMM moves into YMM regs, which is subtle but intentional.
