# Research: sources/bpf-next/arch/mips/kernel/access-helper.h

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/kernel/access-helper.h`
- Purpose: tiny helpers to fetch addresses and instructions from user or kernel memory without duplicating access-mode branches.
- Important symbols: `__get_addr`, `__get_inst16`, `__get_inst32`.
- Dependencies/integration: wraps `get_user` versus `get_kernel_nofault`; likely consumed by exception/decoder code.
- Risks/study notes: helpers return fault codes directly; callers must propagate failure carefully because they are often used in exception paths.
