# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_mig_dev.c

Source group: `group-001244-29fa1612e573`
Grouped report: `Docs/researches/groups/group-001244-29fa1612e573_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_mig_dev.c`
- Purpose: exported wrapper API for VF migration devices.
- Important symbols: `qat_vfmig_create()` resolves `pci_dev` to `adf_accel_dev`, validates the full `qat_migdev_ops` table, allocates `struct qat_mig_dev`, and stores `vf_id`; the other functions are thin forwards into the ops table.
- Dependencies: `linux/qat/qat_mig_dev.h`, ADF device manager, and a per-device `GET_VFMIG_OPS(accel_dev)` implementation supplied elsewhere.
- Integration role: provides a common exported ABI for migration users while keeping hardware-specific behavior behind ops callbacks.
- Risks: wrappers assume `mdev` is valid and initialized; lifetime management is minimal, with `qat_vfmig_destroy()` only doing `kfree()`.
- Study notes: create-time validation is strict and requires every operation to be present, including save/load of both state and setup.
