# Research: sources/bpf-next/drivers/firmware/efi/test/efi_test.c

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/efi/test/efi_test.c`
Purpose: misc device exposing EFI runtime services to userspace for testing. Important symbols are the UCS-2 copy helpers, one ioctl handler per runtime service (`efi_runtime_get_variable`, `set_variable`, `get_time`, wake time, variable enumeration, capsule caps, reset, etc.), the ioctl dispatch table in `efi_test_ioctl()`, and access control in `efi_test_open()` via lockdown and `CAP_SYS_ADMIN`. Dependencies: global `efi` runtime ops, userspace copy helpers, miscdevice, and the ioctl ABI from `efi_test.h`. Integration role: acts as a privileged shim from userspace into kernel EFI runtime service calls. Risks/study notes: status translation is intentionally lossy (`EFI_*` errors usually become `-EINVAL` after status is written back), many paths trust caller-provided buffer topology, and reset-system ioctl triggers firmware reset directly.
