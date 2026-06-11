# Research: sources/bpf-next/drivers/char/random.c

Source group: `group-001087-40325d1869c8`
Grouped report: `Docs/researches/groups/group-001087-40325d1869c8_research.md`

## `sources/bpf-next/drivers/char/random.c`
- Purpose: Linux RNG implementation covering initialization, entropy accumulation, ChaCha-based CRNG expansion, `/dev/random`/`/dev/urandom`, `getrandom(2)`, and sysctl exposure.
- Important symbols: readiness state `crng_init`/`crng_is_ready`; base/per-CPU CRNGs (`base_crng`, `crngs`); entropy pool `input_pool` using BLAKE2s; core routines `extract_entropy`, `crng_reseed`, `crng_make_state`, `_get_random_bytes`, `get_random_bytes_user`; collector entry points like `add_device_randomness`, `add_interrupt_randomness`, `add_input_randomness`, `add_hwgenerator_randomness`.
- Configuration/dependencies: uses ChaCha20, BLAKE2s, vDSO shared RNG state, notifier chains, PM hooks, optional VMGENID/sysctl/block integration; behavior differs before/after readiness and under boot params `random.trust_cpu` and `random.trust_bootloader`.
- Integration role: central kernel randomness service for both in-kernel consumers and user-space character devices/syscall interfaces; `/dev/random` now mainly differs by blocking-on-read semantics.
- Risks/study notes: many paths are intentionally lock-minimized and rely on per-CPU/local locks plus generation counters; early-boot behavior and entropy crediting are subtle; `urandom` still serves data before readiness, with warnings and opportunistic entropy generation.
