# Research: sources/bpf-next/drivers/ata/libahci.c

Source group: `group-001042-925168f34861`
Grouped report: `Docs/researches/groups/group-001042-925168f34861_research.md`

## `sources/bpf-next/drivers/ata/libahci.c`
Purpose: shared AHCI low-level implementation for libata, covering controller init/reset, port lifecycle, command issue/completion, interrupt handling, SATA link power management, enclosure-management LEDs, FIS-based switching, and PM hooks.

Important symbols/configuration: exported ops `ahci_ops` and `ahci_pmp_retry_srst_ops`; module params `skip_host_reset`, `ignore_sss`, `ahci_em_messages`, `devslp_idle_timeout`; sysfs groups `ahci_shost_groups` and `ahci_sdev_groups`. Central state flows through `struct ahci_host_priv` and per-port `struct ahci_port_priv`. Core routines include `ahci_save_initial_config()`, `ahci_reset_controller()`, `ahci_init_controller()`, `ahci_host_activate()`, `ahci_port_start()/stop()`, `ahci_qc_prep()`, `ahci_qc_issue()`, `ahci_error_intr()`, `ahci_softreset()/hardreset()`, and FBS/DEVSLP helpers.

Dependencies: MMIO register definitions from `ahci.h`, libata core abstractions for queued commands / EH / PMP, runtime PM, DMA coherent allocation, timer APIs, sysfs device attributes, and optional PM suspend hooks.

Integration role: this is the reusable AHCI substrate that vendor drivers and platform drivers build on. It normalizes HBA capabilities, fixes them up using host flags, restores config after reset, allocates command/FIS DMA areas per port, wires libata callbacks, handles host or per-port IRQ models, and exposes capability/EM controls to sysfs. It also bridges hardware features like NCQ, PMP, FBS, ALPM, DEVSLP, SNotification, and enclosure LEDs into libata semantics.

Risks: many code paths assume strict MMIO semantics and ordering; resets and engine stop/start are timing-sensitive and can fail differently on broken silicon; FBS and PMP add link-selection complexity in completion/error paths; `ahci_save_initial_config()` rewrites capability interpretation based on host flags, so wrong flags can misrepresent hardware; sysfs EM buffer access is guarded but still depends on controller EM behavior; PM/runtime-PM balance is spread across attribute handlers and port lifecycle code.

Study notes: useful study anchors are 1) initialization path (`ahci_save_initial_config` -> `ahci_reset_controller` -> `ahci_init_controller` -> `ahci_host_activate`), 2) I/O path (`ahci_qc_prep` -> `ahci_qc_issue` -> interrupt handlers -> `ahci_qc_complete`), and 3) recovery path (`ahci_error_intr` -> libata EH -> reset helpers). This file is the behavioral core of AHCI in libata.
