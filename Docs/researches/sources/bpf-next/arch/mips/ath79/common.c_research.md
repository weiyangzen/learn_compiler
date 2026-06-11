# Research: sources/bpf-next/arch/mips/ath79/common.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/ath79/common.c`
Purpose: ath79 SoC-common low-level helpers for DDR controller init/flush, PCI DDR windows, reset-register writes, and exported frequency/base globals (`ath79_cpu_freq`, `ath79_ahb_freq`, `ath79_ddr_freq`, `ath79_reset_base`). Dependencies: SoC ID helpers and register macros from `asm/mach-ath79/*`, `ioremap`, raw MMIO, spinlocks. Integration: used early by platform setup and other arch drivers that need reset or DDR maintenance. Risks/study notes: hardcoded per-SoC register selection and offset differences; `BUG()`/`BUG_ON()` on unsupported states; `ath79_ddr_wb_flush()` busy-waits and assumes init already ran.
