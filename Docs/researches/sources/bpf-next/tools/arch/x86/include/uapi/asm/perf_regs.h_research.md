# Research: sources/bpf-next/tools/arch/x86/include/uapi/asm/perf_regs.h

Source group: `group-004414-27cf9c8bd714`
Grouped report: `Docs/researches/groups/group-004414-27cf9c8bd714_research.md`

## `sources/bpf-next/tools/arch/x86/include/uapi/asm/perf_regs.h`
- Enumerates x86 register IDs used by perf sample/register APIs. General-purpose registers are contiguous; XMM registers start at bit position 32 and advance by 2 to represent 128-bit width.
- `PERF_REG_EXTENDED_MASK` marks the non-GPR region. Integration role is perf userspace/kernel agreement on register numbering. Risk: consumers must respect the sparse XMM numbering rather than assuming a dense enum.
