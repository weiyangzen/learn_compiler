# Research: sources/bpf-next/include/linux/resource.h

Source group: `group-003807-90b77a2bb0f1`
Grouped report: `Docs/researches/groups/group-003807-90b77a2bb0f1_research.md`

## `sources/bpf-next/include/linux/resource.h`
Purpose: tiny wrapper around the UAPI resource definitions plus the kernel-side `getrusage()` declaration. It depends on `<uapi/linux/resource.h>` and forward-declares `struct task_struct`. Integration role is to expose the kernel implementation hook while reusing the user ABI types from UAPI. Study note: this header is intentionally minimal and does not define resource management logic.
