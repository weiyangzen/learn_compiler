# Research: sources/bpf-next/arch/powerpc/include/asm/spu.h

Source group: `group-000816-01d56537312d`
Grouped report: `Docs/researches/groups/group-000816-01d56537312d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/spu.h`
- Core Cell SPU architecture header defining command opcodes, event bits, major SPU runtime structures, and the memory-mapped hardware state layout.
- Important content includes DMA/MFC command constants, event/status bits, `struct spu`, `struct cbe_spu_info`, syscalls/spufs registration hooks, and the huge register-map structs `spu_problem`, `spu_priv2`, and `spu_priv1` with many field-specific bit definitions.
- Dependencies are broad: workqueues, devices, mutexes, generic register definitions, coprocessor support, MM integration, and spinlocks. Integration spans SPU scheduling, IRQ handling, context management, DMA programming, MMU/SLB setup, sys_spu_create/spufs, and low-level hardware access.
- Risks/study notes: this is ABI/binary-layout critical; register block offsets are encoded via padding arrays and must match hardware exactly. The comments and constants are the primary map when tracing SPU faults, DMA commands, or context state.
