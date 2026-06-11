# Research: sources/bpf-next/lib/crypto/powerpc/chacha.h

Source group: `group-003963-33fc6fa3f62c`
Grouped report: `Docs/researches/groups/group-003963-33fc6fa3f62c_research.md`

## `sources/bpf-next/lib/crypto/powerpc/chacha.h`
Architecture glue that exposes `chacha_p10le_8x`, gates it behind static key `have_p10`, and wraps execution with `vsx_begin()/vsx_end()` using `enable_kernel_vsx()`. It integrates into generic ChaCha via `chacha_crypt_arch()` and `chacha_mod_init_arch()`, chunking work to `SZ_4K`; risk is mostly execution-context handling and correct counter advancement after `chacha_p10_do_8x()` updates `state->x[12]`.
