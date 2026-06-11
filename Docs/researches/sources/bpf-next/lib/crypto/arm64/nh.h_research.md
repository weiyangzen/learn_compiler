# Research: sources/bpf-next/lib/crypto/arm64/nh.h

Source group: `group-003960-0321e2f1785a`
Grouped report: `Docs/researches/groups/group-003960-0321e2f1785a_research.md`

## `sources/bpf-next/lib/crypto/arm64/nh.h`
- Purpose: arm64 NH dispatch wrapper.
- Important symbols/config: static key `have_neon`; `nh_arch()` only accelerates when `message_len >= 64`, ASIMD is available, and SIMD use is allowed; `nh_mod_init_arch()` probes ASIMD.
- Dependencies: `nh_neon`, SIMD helpers, CPU feature helpers.
- Integration role: avoids paying SIMD setup cost for small NH inputs and hides backend selection from callers.
- Risks: returns `false` rather than performing the operation itself, so higher-level code must always have a generic fallback path.
- Study notes: the size threshold is a performance policy choice, not a correctness requirement of NH itself.
