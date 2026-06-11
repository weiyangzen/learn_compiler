# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_hw_ip.c

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_hw_ip.c`
- Purpose: direct NPU IP block control: host subsystem setup, idle generation, power island bring-up, AXI/TOP NOC enablement, snoop/MMU override programming, SoC CPU boot, watchdog disable, IPC FIFO access, IRQ enable/disable/dispatch, doorbell write, and failure diagnostics.
- Important symbols: generation-specific qreqn/qacceptn/qdeny checks, `ivpu_hw_ip_host_ss_configure()`, `ivpu_hw_ip_pwr_domain_enable()`, `ivpu_hw_ip_snoop_disable()`, `ivpu_hw_ip_tbu_mmu_enable()`, `ivpu_hw_ip_soc_cpu_boot()`, `ivpu_hw_ip_irq_handler_{37xx,40xx}()`, `ivpu_hw_ip_db_set()`.
- Dependencies/integration: depends on both register headers, FW boot mode/entry point, MMU/IPC/PM hooks, and shared reg I/O macros.
- Risks/study notes: sequencing is delicate. This file contains visibly swapped helpers: `pwr_island_drive_37xx()` reads/writes 40xx registers and `pwr_island_drive_40xx()` uses 37xx registers, which is a clear code-reading hotspot.
