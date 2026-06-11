# Research: sources/bpf-next/drivers/crypto/rockchip/rk3288_crypto.c

Source group: `group-001248-43cfdefd9ef5`
Grouped report: `Docs/researches/groups/group-001248-43cfdefd9ef5_research.md`

## `sources/bpf-next/drivers/crypto/rockchip/rk3288_crypto.c`
- Purpose: Rockchip crypto engine platform/core driver handling clocks, reset, PM, IRQ, engine creation, algorithm registration, and debugfs stats.
- Important symbols/configuration: global `rocklist` device list, SoC variant tables (`rk3288_variant`, `rk3328_variant`, `rk3399_variant`), PM autosuspend, IRQ handler `rk_crypto_irq_handle()`, and shared algorithm list `rk_cipher_algs[]`.
- Dependencies: crypto engine, runtime PM, reset/clock frameworks, debugfs, OF match data, the algorithm descriptors defined in companion files.
- Integration role: first probed device registers all algorithms globally and debugfs; additional devices join the rotation list used by `get_rk_crypto()`.
- Risks/study notes: error unwind in `rk_crypto_register()` uses `rk_cipher_algs[i]` instead of `rk_cipher_algs[k]` in one branch, which looks incorrect; only the first device triggers global algorithm registration, so multi-device behavior depends on list rotation rather than per-device algorithm instances.
