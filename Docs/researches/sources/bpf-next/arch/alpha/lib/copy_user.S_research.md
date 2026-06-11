# Research: sources/bpf-next/arch/alpha/lib/copy_user.S

Source group: `group-000680-1f2c354ef0ae`
Grouped report: `Docs/researches/groups/group-000680-1f2c354ef0ae_research.md`

## `sources/bpf-next/arch/alpha/lib/copy_user.S`
- Purpose: generic `__copy_user` assembly routine for copying between kernel/user memory with per-access fault recovery.
- Important symbols/config: `EXI` and `EXO` distinguish source-fault vs destination-fault fixup labels; supports misaligned destination alignment, aligned/misaligned quad loops, and byte tails; returns remaining byte count in `$0`.
- Dependencies/integration/risk: core usercopy ABI path; readable but intricate control flow means fixup correctness and partial-copy accounting are the main study points.
