# Research: sources/bpf-next/arch/loongarch/include/asm/stackprotector.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/stackprotector.h`
- Purpose/keys: declares `__stack_chk_guard` and provides `boot_init_stack_canary()` to seed current task and global canary.
- Deps/role: boot-time integration point for GCC stack protector.
- Risks/notes: comment correctly notes it must be called from never-returning code and always inlined.
