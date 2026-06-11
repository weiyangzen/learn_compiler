# Research: sources/bpf-next/drivers/net/ethernet/marvell/mvneta_bm.h

Source group: `group-002528-a6e8a8719d90`
Grouped report: `Docs/researches/groups/group-002528-a6e8a8719d90_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/mvneta_bm.h`
- Purpose: register map, bitfields, pool sizing constants, core BM structs, and the public API/stub layer for `CONFIG_MVNETA_BM`.
- Important symbols: `struct mvneta_bm` holds mapped regs, clock, platform device, BPPI SRAM info, and pool array; `struct mvneta_bm_pool` wraps `struct hwbm_pool` with BM-specific state like `type`, `pkt_size`, `buf_size`, DMA-visible BPPE storage, and `port_map`.
- Hardware interface: macros define BM config/command/XBAR/pool/intr registers and packet/buffer sizing helpers such as `MVNETA_RX_BUF_SIZE(pkt_size)`. Inline `mvneta_bm_pool_put_bp()`/`get_bp()` perform relaxed MMIO accesses into the BPPI SRAM aperture.
- Configuration role: the `#if IS_ENABLED(CONFIG_MVNETA_BM)` split lets client drivers compile against the same API with no-op fallbacks when BM support is disabled.
- Risks: several APIs expose `u32` buffer pointer semantics (`mvneta_bm_pool_get_bp()` returns `u32`), which matches the implementation’s 32-bit cookie model and is a portability constraint. `port_map` is just `u8`, so sharing semantics are limited to 8 ports.
- Study notes: this header is both a hardware spec summary and an ABI contract for peer driver code. Read it alongside `mvneta_bm.c` to map each helper to its register effects.
