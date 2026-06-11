# Research: sources/bpf-next/lib/crypto/arm/nh.h

Source group: `group-003959-4bf73b08888a`
Grouped report: `Docs/researches/groups/group-003959-4bf73b08888a_research.md`

## `sources/bpf-next/lib/crypto/arm/nh.h`
Dispatch shim for ARM NH acceleration. `nh_arch()` only takes the NEON path for messages at least 64 bytes long and when both the static key and `may_use_simd()` are true; otherwise it returns `false` so the caller can use a generic implementation. Integration role is slightly different from other wrappers because it reports whether it handled the work. Risk is small; the interesting detail is the built-in cutoff, which avoids NEON overhead on short messages.
