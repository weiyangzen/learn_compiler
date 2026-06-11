# Research: sources/bpf-next/drivers/media/rc/img-ir/img-ir-core.c

Source group: `group-002229-86663a9ba239`
Grouped report: `Docs/researches/groups/group-002229-86663a9ba239_research.md`

## `sources/bpf-next/drivers/media/rc/img-ir/img-ir-core.c`
- Purpose: common platform-driver core for the ImgTec IR block, delegating actual raw/hardware decode work to mode-specific helpers.
- Important symbols: `img_ir_isr`, `img_ir_setup`, `img_ir_probe/remove`, `img_ir_ident`, and PM ops.
- Dependencies: platform resources, MMIO, IRQs, clocks (`core` and `sys`), spinlock protection, and helper APIs from `img-ir.h` / mode-specific code.
- Integration role: owns resource acquisition, clock management, IRQ dispatch, and global setup; raw and hardware decode submodules plug into it via `img_ir_probe_raw/hw`, `img_ir_isr_raw/hw`, and setup/remove helpers.
- Risks: probe succeeds if either raw or hardware path initializes, so partial functionality is normal; sys clock must be enabled before register access and is treated as probe-fatal on failure.
- Study notes: IRQ flow clears status before filtering through the enable mask, then dispatches to raw or hardware handlers based on both IRQ bits and runtime mode enable state.
