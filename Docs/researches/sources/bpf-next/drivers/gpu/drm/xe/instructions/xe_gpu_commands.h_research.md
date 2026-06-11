# Research: sources/bpf-next/drivers/gpu/drm/xe/instructions/xe_gpu_commands.h

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/instructions/xe_gpu_commands.h`
Defines assorted GPU command constants and bitfields outside the MI/GFXPIPE tables, including blit commands, `PIPE_CONTROL`, `MEM_COPY`, and platform-specific MOCS/CCS masks. It depends on `regs/xe_reg_defs.h`. Integration role is low-level packet assembly across blitter/render paths; risks are platform-conditioned masks like XE2 vs pre-XE2 variants and the dense `PIPE_CONTROL` flag set where invalid combinations are easy to form elsewhere.
