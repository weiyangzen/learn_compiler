# Research: sources/bpf-next/drivers/platform/x86/intel/rst.c

Source group: `group-003087-96f5bdb6b06e`
Grouped report: `Docs/researches/groups/group-003087-96f5bdb6b06e_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/rst.c`
Small ACPI/platform shim for Intel Rapid Start Technology exposing `wakeup_events` and `wakeup_time` sysfs files backed by firmware methods `GFFS/SFFS` and `GFTV/SFTV`. Integration is straightforward `platform_driver` + `device_create_file()` on ACPI companion device `INT3392`; study notes: this is essentially policy-free firmware plumbing, with risks limited to minimal validation, legacy `sprintf()` use in sysfs paths, and opaque ACPI error mapping to `-EINVAL`.
