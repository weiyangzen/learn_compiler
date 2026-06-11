# Research: sources/bpf-next/drivers/scsi/isci/scu_task_context.h

Source group: `group-003215-9da22c39090b`
Grouped report: `Docs/researches/groups/group-003215-9da22c39090b_research.md`

## `sources/bpf-next/drivers/scsi/isci/scu_task_context.h`
- Purpose: defines the full SCU task-context layout, protocol-specific subcontexts, SGL element formats, command-encoding macros, and several protocol/task-type constants.
- Important symbols/configuration: `SCU_CONTEXT_COMMAND_*` macros encode POST/DUMP TC/RNC operations; `SCU_TASK_CONTEXT_PROTOCOL_*`, `SCU_TASK_PRIORITY_*`, and `scu_ssp_task_type`/`scu_sata_task_type` drive task-context construction; `struct scu_task_context` is the main hardware descriptor written by `request.c`.
- Dependencies: standalone hardware-definition header, but it is central to both request and remote-node code. `request.h` also embeds `struct scu_sgl_element_pair` arrays defined here.
- Integration role: hardware-facing ABI for all I/O submission. `request.c` fills protocol-independent header fields, protocol union members, IU DMA pointers, SGLs, DIF settings, and post-context command words based on these definitions.
- Risks: packed struct plus bitfields means ABI sensitivity to compiler behavior and endianness assumptions. Comments label many fields “must be set to 0” or “read only”; misuse could trigger hardware faults. The command-encoding helpers are easy to misapply because “type,” “subtype,” and “fulltype” overlap.
- Study notes: the layout is organized by hardware offsets; reading it alongside the constructors in `request.c` is the fastest way to learn which fields matter for SSP, STP/SATA, SMP, and DIF-protected I/O.
