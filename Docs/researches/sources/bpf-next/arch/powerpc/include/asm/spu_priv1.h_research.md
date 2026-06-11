# Research: sources/bpf-next/arch/powerpc/include/asm/spu_priv1.h

Source group: `group-000816-01d56537312d`
Grouped report: `Docs/researches/groups/group-000816-01d56537312d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/spu_priv1.h`
- Abstraction layer for privileged SPU operations and SPU management backends.
- It defines `struct spu_priv1_ops` and `struct spu_management_ops`, exports active backend pointers, and provides inline wrappers for interrupt mask/status access, MFC/TLB/resource operations, enumeration, creation/destruction, enable/disable, and affinity init.
- Integration role is platform decoupling: SPU core code can call these wrappers without knowing the underlying OF/hypervisor/native implementation.
- Risks/study notes: everything assumes backend pointers are initialized; missing backend setup would fail catastrophically. This header is a good index for which privileged SPU operations are considered platform-variable.
