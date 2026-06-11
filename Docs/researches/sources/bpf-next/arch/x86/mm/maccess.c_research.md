# Research: sources/bpf-next/arch/x86/mm/maccess.c

Source group: `group-000949-c05c2368a0db`
Grouped report: `Docs/researches/groups/group-000949-c05c2368a0db_research.md`

## `sources/bpf-next/arch/x86/mm/maccess.c`
- Purpose: policy check for `copy_from_kernel_nofault()` source addresses.
- Important symbols/config: on x86_64, `copy_from_kernel_nofault_allowed()` rejects userspace and vsyscall addresses, permits everything before `x86_virt_bits` is initialized, then requires canonical addresses; 32-bit only checks `>= TASK_SIZE_MAX`.
- Dependencies/integration/risks/study notes: depends on `boot_cpu_data.x86_virt_bits` and `is_vsyscall_vaddr()`. Risk is early-boot permissiveness by design; later correctness hinges on canonical-address checks matching the active virtual-width.
