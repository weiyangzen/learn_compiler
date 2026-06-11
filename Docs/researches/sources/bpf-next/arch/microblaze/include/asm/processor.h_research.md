# Research: sources/bpf-next/arch/microblaze/include/asm/processor.h

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/include/asm/processor.h`
Purpose: task/thread/process ABI definitions. It sets `TASK_SIZE = CONFIG_KERNEL_START`, `TASK_UNMAPPED_BASE`, defines `struct thread_struct`, `INIT_THREAD`, task stack/register helpers, and kernel stack sizing; dependencies include `current.h` and entry/ptrace layout. Integration role is process context and user/kernel VA split policy.
