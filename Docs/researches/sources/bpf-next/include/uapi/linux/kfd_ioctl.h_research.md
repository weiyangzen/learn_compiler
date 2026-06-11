# Research: sources/bpf-next/include/uapi/linux/kfd_ioctl.h

Source group: `group-003873-c35de0fbba2e`
Grouped report: `Docs/researches/groups/group-003873-c35de0fbba2e_research.md`

## `sources/bpf-next/include/uapi/linux/kfd_ioctl.h`
Purpose: very large ioctl ABI for AMD Kernel Fusion Driver (HSA/compute GPU runtime). Important symbols: version `1.22`, queue/event/memory/SVM/CRIU/runtime-debug structures, many feature enums and flags (`KFD_IOC_ALLOC_MEM_FLAGS_*`, SMI events, SVM attrs, debug exception codes), and ioctl macros `AMDKFD_IOC_*` spanning queue management through trap debugging. Dependencies/integration: includes `<drm/drm.h>` and `<linux/ioctl.h>`; this is the core userspace/kernel contract for ROCm/HSA runtimes, debuggers, profilers, checkpoint/restore, and GPU memory management. Risks/study notes: ABI is extensive, versioned, and stateful; many structs embed pointers/counts or flexible arrays, comments define subtle semantics, and debug/runtime/SVM flows interact, so study by subsystem rather than as one flat file.
