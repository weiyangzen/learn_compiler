# Research: sources/bpf-next/drivers/char/hw_random/exynos-trng.c

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/hw_random/exynos-trng.c`
- Purpose: Exynos TRNG driver supporting both direct-register and secure-firmware (SMC) access modes.
- Important symbols: flag `EXYNOS_SMC`, `exynos_trng_do_read_reg()` FIFO read path, `exynos_trng_do_read_smc()` retrying `HWRNG_RET_RETRY_ERROR`, `exynos_trng_init_reg()` clock-divider programming, SMC opcodes `HWRNG_INIT/EXIT/GET_DATA/RESUME`.
- Dependencies: clocks, runtime PM, optional direct MMIO, Arm SMCCC, DT match data distinguishing legacy vs secure mode.
- Integration role: Abstracts platform differences where entropy is either accessible from Linux or only via secure monitor.
- Risks: SMC path copies 8 bytes per success and can return partial output silently on repeated retry errors; suspend/resume must sequence firmware exit/reinit correctly; direct-register path disables post-processing to expose raw data.
- Study notes: `exynos850` is marked SMC-backed via `.data = (void *)EXYNOS_SMC`.
