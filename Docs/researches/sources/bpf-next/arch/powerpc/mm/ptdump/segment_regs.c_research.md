# Research: sources/bpf-next/arch/powerpc/mm/ptdump/segment_regs.c

Source group: `group-000837-0ea76ff4b244`
Grouped report: `Docs/researches/groups/group-000837-0ea76ff4b244_research.md`

## `sources/bpf-next/arch/powerpc/mm/ptdump/segment_regs.c`
Debugfs dumper for 32-bit segment registers. `seg_show()` reads an SR with `mfsr()`, prints the 256M segment range plus key/device/no-exec/VSID interpretation, `sr_show()` separates user and kernel segments, and `sr_init()` registers the file.

Dependencies are only debugfs and segment-register semantics. Integration role is diagnostic for segment-based 32-bit MMUs; the split at `ALIGN(TASK_SIZE, SZ_256M)` is the main layout assumption.
