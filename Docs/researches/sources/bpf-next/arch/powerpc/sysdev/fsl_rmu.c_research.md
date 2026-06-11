# Research: sources/bpf-next/arch/powerpc/sysdev/fsl_rmu.c

Source group: `group-000853-d2817b39254f`
Grouped report: `Docs/researches/groups/group-000853-d2817b39254f_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/fsl_rmu.c`
- Purpose: Freescale RapidIO RMU support for MPC85xx/MPC86xx: outbound/inbound message mailboxes, doorbells, and port-write handling, plus RMU setup from device tree.
- Key symbols/config: register layout structs (`rio_msg_regs`, `rio_dbell_regs`, `rio_pw_regs`), DMA ring structs (`rio_msg_tx_ring`, `rio_msg_rx_ring`), interrupt handlers (`fsl_rio_tx_handler`, `fsl_rio_rx_handler`, `fsl_rio_dbell_handler`, `fsl_rio_port_write_handler`), init/open/close APIs, many status/mask constants, and `GET_RMM_HANDLE()` indirection through `rio_priv`.
- Dependencies/integration/risks: depends heavily on `fsl_rio.h`, DT IRQ/reg parsing, DMA API, workqueues, kfifo, and external globals/macros such as `rio_regs_win`, `rmu_regs_win`, `dbell`, and `pw`; visible code shows tight global coupling, minimal recovery (`msg_unit_error_handler()` only clears bits), partial queue draining comments (`XXX`), and some clean-up asymmetry (e.g. mailbox close frees descriptor/ring state but not all TX buffers here).
