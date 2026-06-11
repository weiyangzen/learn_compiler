# Research: sources/bpf-next/arch/hexagon/include/asm/hexagon_vm.h

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/hexagon/include/asm/hexagon_vm.h`
Declares the Hypervisor/Virtual Machine trap interface used by Hexagon Linux. It enumerates trap numbers, cache and interrupt op enums, wrapper functions like `__vmcache`, `__vmintop`, `__vmnewmap`, `__vmsetie`, event/cause codes, and several inline convenience wrappers. Integration is broad for IRQ, MMU, cache, and timing on VM-backed systems; this header is the architecture abstraction boundary.
