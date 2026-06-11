# Research: sources/bpf-next/lib/crypto/powerpc/gf128hash.h

Source group: `group-003963-33fc6fa3f62c`
Grouped report: `Docs/researches/groups/group-003963-33fc6fa3f62c_research.md`

## `sources/bpf-next/lib/crypto/powerpc/gf128hash.h`
POWER GHASH/POLYVAL dispatch layer using static key `have_vec_crypto`, exporting prepare/mul/blocks arch hooks and falling back to generic polynomial routines when SIMD is unavailable. It depends on VSX enable/disable, `gcm_init_p8/gcm_gmult_p8/gcm_ghash_p8`, endian conversion helpers (`ghash_key_to_polyval`, `polyval_acc_to_ghash`), and CPU feature probes; risk is mostly format conversion correctness and safe SIMD use under preemption/pagefault constraints.
