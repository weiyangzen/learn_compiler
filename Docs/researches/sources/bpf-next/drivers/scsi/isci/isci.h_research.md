# Research: sources/bpf-next/drivers/scsi/isci/isci.h

Source group: `group-003213-8d8987deb794`
Grouped report: `Docs/researches/groups/group-003213-8d8987deb794_research.md`

## `sources/bpf-next/drivers/scsi/isci/isci.h`
- Purpose: subsystem-wide base definitions for the `isci` driver: constants, queue sizing, global status enums, timer/state-machine infrastructure, endian conversion helper, and interrupt prototypes.
- Important symbols/configuration: hardware sizing constants (`SCI_MAX_*`, `SCU_MAX_*`) define controller limits and ring sizes; `check_sizes()` uses build-time assertions to enforce power-of-two assumptions; `enum sci_status`, `enum sci_io_status`, and `enum sci_task_status` are the common result vocabulary across the driver.
- Dependencies: relies on kernel timer, interrupt, and type APIs; included by most `isci` sources as the common low-level header.
- Integration role: provides the abstract control framework used by controller and PHY code. `struct sci_timer`, `sci_init_timer()`, `sci_mod_timer()`, `sci_del_timer()`, plus `struct sci_base_state_machine` underpin nearly every asynchronous flow.
- Risks: limits and tag sizing are ABI-like for the subsystem, so changes ripple through ring management, DMA allocation, and hardware register programming; the `sci_swab32_cpy()` helper assumes word-aligned buffers and “big endian dword” device framing semantics.
- Study notes: this is the right file to consult before reading implementation code. Understand the sizing macros, timer cancellation model, and `SCI_FAILURE_*` taxonomy first.
