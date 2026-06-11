# Research: sources/bpf-next/include/linux/via-core.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/via-core.h`
Purpose: common core definitions for VIA framebuffer/subdevices. Important symbols: port type/mode enums, `via_port_cfg`, PM hook registration, `viafb_dev`, interrupt bits, optional camera DMA APIs/registers, indexed VGA register helpers. Dependencies: PCI, MMIO, spinlocks, optional camera/scatterlist via includers. Integration role: central shared state and low-level register access for VIA graphics-related drivers. Risks: comments explicitly warn indexed register helpers are racy unless `reg_lock` is held; many register macros are raw offsets/bit positions. Study notes: `viafb_dev` separates framebuffer memory from engine MMIO and optionally reserves camera DMA framebuffer slices.
