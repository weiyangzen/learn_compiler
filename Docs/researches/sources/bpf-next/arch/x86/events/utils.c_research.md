# Research: sources/bpf-next/arch/x86/events/utils.c

Source group: `group-000912-1dca7037444f`
Grouped report: `Docs/researches/groups/group-000912-1dca7037444f_research.md`

## `sources/bpf-next/arch/x86/events/utils.c`
- Purpose: decodes x86 control-flow instructions to classify branch records and map x86-specific branch classes to generic perf branch types.
- Important symbols/config: `decode_branch_type()`, `get_branch_type()`, `branch_type()`, `branch_type_fused()`, `common_branch_type()`, `branch_map[]`. Supports fused-branch recovery by scanning forward within `MAX_INSN_SIZE`.
- Dependencies/integration: uses x86 instruction decoder (`asm/insn.h`), `kernel_ip()` from perf header, user-copy helpers, and perf branch-type enums.
- Risks/study notes: classification depends on safe instruction fetch and partial decode success. Kernel “from” addresses are validated to avoid user-controlled bogus LBR IPs. Ring-transition logic post-processes decoded branches into IRQ/fault classification.
