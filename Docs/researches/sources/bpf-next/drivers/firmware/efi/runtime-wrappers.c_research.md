# Research: sources/bpf-next/drivers/firmware/efi/runtime-wrappers.c

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/runtime-wrappers.c`
- Purpose: serialize EFI runtime service calls and execute them from a workqueue with arch-specific virtual-map setup/teardown.
- Important symbols/config: `efi_queue_work`/`__efi_queue_work()`, global `efi_rts_work`, `efi_runtime_lock`, `efi_call_rts()`, `efi_native_runtime_setup()`, per-service `virt_efi_*` wrappers.
- Dependencies: workqueues, completions, semaphore serialization, `arch_efi_call_virt*()` hooks, global `efi.runtime`.
- Integration role: main runtime-services invocation layer used after boot; enforces UEFI reentrancy constraints and provides both blocking and limited nonblocking variants.
- Risks/study notes: effectively one global lock for all runtime services; IRQ flag corruption is detected and taints the kernel; reset-system uses a direct locked path because it does not return normally.
