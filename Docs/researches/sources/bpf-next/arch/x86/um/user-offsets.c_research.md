# Research: sources/bpf-next/arch/x86/um/user-offsets.c

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/user-offsets.c`
Purpose: generates host register and constant offsets used by shared UML host/userspace code. Important symbols: `DEFINE(HOST_*)`, `UM_FRAME_SIZE`, `UM_POLL*`, `UM_PROT_*`. Dependencies: host libc/kernel `struct user_regs_struct`, `linux/kbuild.h`, bitness. Integration role: source of `include/generated/user_constants.h`, which many `sysdep` headers depend on. Risks/study notes: generated values are host-ABI sensitive; 64-bit omits some segment registers under `#if 0`.
