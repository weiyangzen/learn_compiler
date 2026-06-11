# Research: sources/bpf-next/arch/s390/include/asm/runtime-const.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/runtime-const.h`
Implements runtime patchable constants by emitting fixup records into dedicated sections. `runtime_const_ptr()` and `runtime_const_shift_right_32()` place placeholder immediates and record offsets, `runtime_const_init()` resolves section bounds, and fixup helpers patch pointer halves or shift immediates via `s390_kernel_write()`. Integration is with early runtime patching/build sections, and the major study point is that this is self-modifying kernel text/data machinery with strict instruction-format assumptions.
