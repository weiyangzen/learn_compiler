# Research: sources/bpf-next/drivers/nvmem/stm32-romem.c

Source group: `group-002939-02b4062927b4`
Grouped report: `Docs/researches/groups/group-002939-02b4062927b4_research.md`

## `sources/bpf-next/drivers/nvmem/stm32-romem.c`
Main STM32 ROMEM/BSEC NVMEM driver supporting three access modes visible here: raw MMIO read-only ROMEM, legacy secure-monitor BSEC access (`arm_smccc_smc`), and OP-TEE PTA-backed BSEC access. Probe selects behavior from `stm32_romem_cfg` match data (`size`, `lower`, `ta`), prefers the TA when required or when OP-TEE is present, and otherwise falls back to SMC if supported; lower OTPs may be read from shadow registers while upper OTPs go through secure services. Risks/study notes: writes are limited to 32-bit aligned words, upper-word programming is explicitly “only once” territory, and the fallback logic is intentionally asymmetric: TA failure is fatal when `.ta = true`.
