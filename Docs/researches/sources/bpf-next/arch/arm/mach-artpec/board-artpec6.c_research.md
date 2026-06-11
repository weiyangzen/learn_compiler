# Research: sources/bpf-next/arch/arm/mach-artpec/board-artpec6.c

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/mach-artpec/board-artpec6.c`
Machine setup for ARTPEC-6. `artpec6_init_machine()` writes a syscon DMA config register to enable PL011 UART DMA burst mode; `artpec6_l2c310_write_sec()` uses `arm_smccc_smc()` with `SECURE_OP_L2C_WRITEREG` to update L2C310 registers through secure firmware; the `DT_MACHINE_START` block also sets L2C aux mask/value. Integration role is secure-cache and board init policy; risks are firmware dependency for secure monitor calls and the silent ignore of missing syscon except for skipped DMA tuning.
