# Research: sources/bpf-next/lib/crypto/arm/blake2b.h

Source group: `group-003959-4bf73b08888a`
Grouped report: `Docs/researches/groups/group-003959-4bf73b08888a_research.md`

## `sources/bpf-next/lib/crypto/arm/blake2b.h`
Runtime dispatch wrapper for ARM BLAKE2b compression. `have_neon` is a static key enabled from `elf_hwcap & HWCAP_NEON`; `blake2b_compress()` uses generic code unless SIMD is both allowed (`may_use_simd()`) and enabled, then processes at most `SZ_4K / BLAKE2B_BLOCK_SIZE` blocks per `scoped_ksimd()` region. Integration role is safe kernel-SIMD gating plus chunking to limit long non-preemptible SIMD sections. Risk is low; the main thing to verify is that callers tolerate chunked processing and that NEON enablement stays consistent with the module init path.
