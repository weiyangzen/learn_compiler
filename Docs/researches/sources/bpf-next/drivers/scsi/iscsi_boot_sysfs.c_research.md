# Research: sources/bpf-next/drivers/scsi/iscsi_boot_sysfs.c

Source group: `group-003216-3ea638df0d57`
Grouped report: `Docs/researches/groups/group-003216-3ea638df0d57_research.md`

## `sources/bpf-next/drivers/scsi/iscsi_boot_sysfs.c`
- Purpose: generic sysfs export layer for iSCSI boot metadata such as target, Ethernet, initiator, and ACPI/iBFT information.
- Important symbols: `struct iscsi_boot_attr`, `iscsi_boot_show_attribute()`, the `iscsi_boot_rd_attr` macro, `iscsi_boot_create_*()` helpers, and `iscsi_boot_destroy_kset()`.
- Dependencies: Linux kobject/sysfs APIs, `CAP_SYS_ADMIN` checks, and externally defined `struct iscsi_boot_kobj` / `struct iscsi_boot_kset` contracts from `<linux/iscsi_boot_sysfs.h>`.
- Integration role: drivers provide per-object `show`, `is_visible`, and `release` callbacks plus opaque `data`; this file creates the kobjects, groups attributes, exposes them under `firmware_kobj`, and owns lifetime cleanup.
- Risks: visibility dispatch is long hand-written `if` chains, so attribute/type mismatches are easy to introduce; reads are restricted to `CAP_SYS_ADMIN`; failure path intentionally nulls `release` before `kobject_put()` to avoid double-free assumptions.
- Study notes: object naming patterns are fixed (`target%d`, `ethernet%d`, `initiator`, `acpi_header`); `iscsi_boot_create_host_kset()` derives the root directory name as `iscsi_boot%u`.
