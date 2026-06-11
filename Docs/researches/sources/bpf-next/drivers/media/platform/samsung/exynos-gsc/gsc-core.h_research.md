# Research: sources/bpf-next/drivers/media/platform/samsung/exynos-gsc/gsc-core.h

Source group: `group-002209-462b839c40ee`
Grouped report: `Docs/researches/groups/group-002209-462b839c40ee_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/exynos-gsc/gsc-core.h`
- Purpose: shared header for the Exynos G-Scaler driver, defining driver state, format/frame/scaler objects, variant metadata, and hardware/helper prototypes.
- Important symbols: core structs `gsc_fmt`, `gsc_frame`, `gsc_ctx`, `gsc_dev`, `gsc_variant`, `gsc_driverdata`; state/flag enums and macros (`ST_M2M_*`, `GSC_CTX_*`, `is_yuv420()`, `is_tiled()`); inline helpers for IRQ bits, state locking, and context/frame lookup.
- Dependencies/integration: included by `gsc-core.c` and the unseen companion source files; bridges policy code with low-level register helpers declared at the end of the file.
- Risks/study notes: the header mixes public driver model, inline MMIO helpers, and hardware API declarations, so it is the map for understanding how `gsc-core.c` delegates to `gsc-regs.o`/`gsc-m2m.o`; several fields in `gsc_ctx` are protected by the device spinlock, so study the lock helpers before changing state handling.
