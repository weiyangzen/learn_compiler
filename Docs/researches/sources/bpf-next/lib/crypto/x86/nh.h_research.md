# Research: sources/bpf-next/lib/crypto/x86/nh.h

Source group: `group-003966-7dfcc1f38a3b`
Grouped report: `Docs/researches/groups/group-003966-7dfcc1f38a3b_research.md`

## `sources/bpf-next/lib/crypto/x86/nh.h`
- Purpose: x86 NH dispatch wrapper.
- Important symbols/config: static keys `have_sse2`, `have_avx2`; entry points `nh_sse2`, `nh_avx2`; wrapper `nh_arch`; init hook `nh_mod_init_arch`.
- Dependencies: FPU API, x86 feature checks, `cpu_has_xfeatures()` for AVX2, and the surrounding generic NH implementation contract.
- Integration role: selects SIMD NH only for `message_len >= 64` and when FPU/SIMD use is safe, otherwise returns `false` so higher-level code can fall back.
- Risks/study notes: unlike many wrappers here, `nh_arch()` returns a `bool` rather than directly invoking generic code on failure, so callers must honor that API. AVX2 is enabled only when both hardware support and xstate availability are confirmed.
