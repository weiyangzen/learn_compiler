# Research: sources/bpf-next/drivers/soc/ti/Kconfig

Source group: `group-003295-8a5bd68ff663`
Grouped report: `Docs/researches/groups/group-003295-8a5bd68ff663_research.md`

## `sources/bpf-next/drivers/soc/ti/Kconfig`
Purpose: Kconfig menu for TI SoC support under `drivers/soc/ti`.

Important symbols/configuration:
- Top-level `menuconfig SOC_TI`.
- Feature toggles for Keystone Navigator QMSS/DMA, AMx3 PM and wakeup M3 IPC, K3 Ring Accelerator, K3 SoC info, and PRUSS.
- `TI_SCI_INTA_MSI_DOMAIN` is defined outside the `SOC_TI` menu and silently selects `GENERIC_MSI_IRQ`.

Dependencies:
- Options are tightly gated by SoC families such as `ARCH_KEYSTONE`, `ARCH_K3`, `SOC_AM33XX`, `SOC_AM43XX`, and helper subsystems like `WKUP_M3_RPROC`, `TI_SCI_INTA_IRQCHIP`, `SOC_BUS`, `MFD_SYSCON`.

Integration role:
- Drives which TI SoC driver objects get built in the adjacent Makefile.

Risks:
- Build availability depends on architecture symbols; some options also allow `COMPILE_TEST`, so compile coverage can exceed runtime relevance.
- Help text has a small typo in `KEYSTONE_NAVIGATOR_DMA` (“Say y tp”).

Study notes:
- This file is pure configuration metadata; there is no runtime behavior here.
