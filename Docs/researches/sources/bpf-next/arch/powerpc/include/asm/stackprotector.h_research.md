# Research: sources/bpf-next/arch/powerpc/include/asm/stackprotector.h

Source group: `group-000816-01d56537312d`
Grouped report: `Docs/researches/groups/group-000816-01d56537312d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/stackprotector.h`
- Stack canary initialization hook for PowerPC.
- `boot_init_stack_canary()` fetches a random canary, stores it in `current->stack_canary`, and mirrors it into PACA on PPC64.
- Dependencies are `reg.h`, `current.h`, `paca.h`, and an external `get_random_canary()` provider.
- Study note: comments stress it must only run in non-returning code paths and be inlined, which reflects early-boot/entry sequencing constraints.
