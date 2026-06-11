# Research: sources/bpf-next/lib/crypto/x86/sm3.h

Source group: `group-003968-70edf319f575`
Grouped report: `Docs/researches/groups/group-003968-70edf319f575_research.md`

## `sources/bpf-next/lib/crypto/x86/sm3.h`
- Purpose: x86 wrapper/dispatch layer for the AVX SM3 transform.
- Important symbols: `sm3_transform_avx`, wrapper `sm3_blocks_avx`, static call `sm3_blocks_x86`, generic dispatcher `sm3_blocks`, and init hook `sm3_mod_init_arch`.
- Dependencies/configuration: uses `<asm/fpu/api.h>` and `<linux/static_call.h>`; runtime guards require AVX, BMI2, and SSE/YMM xfeatures.
- Integration role: provides FPU-safe entry into assembly or falls back to `sm3_blocks_generic`; static call indirection makes the hot path a direct patched call after init.
- Risks/study notes: unlike SHA-512, only one optimized x86 implementation is visible here; no SSSE3/SSE fallback exists in this header, so unsupported CPUs stay on generic code.
