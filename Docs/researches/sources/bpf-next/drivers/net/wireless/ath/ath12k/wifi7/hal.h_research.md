# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal.h

Source group: `group-002743-6699caecb232`
Grouped report: `Docs/researches/groups/group-002743-6699caecb232_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal.h`
- Purpose: Wi-Fi 7 HAL register/mask/header surface. It defines WCSS-relative register bases, ring offset macros, bitfields for TCL/REO/CE/WBM programming, REO status/result structs, and public prototypes for the common Wi-Fi 7 HAL helpers.
- Important symbols/configuration: `HAL_SHADOW_REG(x)` and related shadow-register constants drive HP/TP mirroring. The `HAL_TCL1_*`, `HAL_REO1_*`, `HAL_WBM_*`, and CE macros translate `struct ath12k_hw_regs` fields into chip-relative register addresses. REO command flag macros (`HAL_REO_CMD_FLG_*`, `HAL_REO_CMD_UPD*`) are the contract used by `hal_rx.c`.
- Dependencies: pulls in core ath12k HAL/core headers plus descriptor/TX/RX headers; many macros expect `hal->regs` to be populated from a chip-specific `ath12k_hw_regs`.
- Integration role: this is the compile-time ABI between the common HAL logic and the per-chip register tables. `hal.c`, `hal_rx.c`, and chip files all encode/decode MMIO fields through these macros rather than hardcoding offsets.
- Risks: exact bit definitions matter; a single bad `GENMASK` or offset corrupts hardware programming. The statement-expression offset macros use GNU C extensions (`typeof`, `({ ... })`), so this header assumes kernel toolchain semantics. Optional register fields are only safe if callers know whether a given SoC actually defines them.
- Study notes: when tracing a hardware write, start with the helper in `hal.c`/`hal_rx.c`, then resolve the macro here, then resolve the underlying `ath12k_hw_regs` field in the chip file.
