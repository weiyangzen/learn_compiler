# Research: sources/bpf-next/drivers/firmware/efi/test/efi_test.h

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/efi/test/efi_test.h`
Purpose: userspace/kernel ioctl ABI for the EFI test misc device. It defines packed request structs for variable, time, wakeup, capsule, reset, and supported-mask operations plus `_IO*` ioctl numbers. Dependencies: Linux EFI types only. Integration role: shared contract consumed by `efi_test.c`. Risks/study notes: packed structs carry raw pointers, so ABI is architecture/compat sensitive and meant for tightly matched kernel/userspace environments.
