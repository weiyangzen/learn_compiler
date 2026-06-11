# Research: sources/bpf-next/drivers/scsi/isci/init.c

Source group: `group-003213-8d8987deb794`
Grouped report: `Docs/researches/groups/group-003213-8d8987deb794_research.md`

## `sources/bpf-next/drivers/scsi/isci/init.c`
- Purpose: module entry/probe layer. It declares PCI IDs, module parameters, sysfs attributes, libsas/scsi host templates, PCI init and IRQ setup, OEM/user parameter loading/validation flow, host allocation, probe/remove, and suspend/resume hooks.
- Important symbols/configuration: `isci_id_table` enumerates supported Intel device IDs; module params like `phy_gen`, `max_concurr_spinup`, timeout knobs, and `cable_selection_override` feed `sci_user_parameters_set()` and cable/AFE behavior; `isci_sht` and `isci_transport_ops` bind the driver into SCSI host and libsas frameworks.
- Dependencies: uses PCI managed-resource helpers, firmware/EFI option ROM probing helpers, libsas registration, and controller entrypoints from `host.c`. `isci_host_alloc()` bridges firmware/default parameters into live controller objects before `scsi_add_host()` and `sas_register_ha()`.
- Integration role: owns top-level lifecycle from module load to host scan. It decides firmware-source precedence: EFI variable/oprom first, then external firmware, then built-in defaults.
- Risks:
  - Probe path mixes several configuration sources and validation layers; fallback behavior is permissive and may mask platform misconfiguration.
  - `isci_setup_interrupts()` prefers MSI-X and falls back to shared INTx; partial MSI-X setup unwind must stay correct.
  - `isci_host_alloc()` returns `NULL` for many validation/init failures, collapsing specific failure causes into generic allocation-like behavior for callers.
- Study notes: follow `isci_pci_probe()` to understand real startup. `isci_host_alloc()` is the key constructor, and its ordering matters: defaults -> module params -> OEM params -> per-port/per-phy init -> `isci_host_init()` -> SCSI/libsas registration.
