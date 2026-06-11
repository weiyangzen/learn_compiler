# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_fw_mips.h

Source group: `group-001697-ef3c2a5b58fc`
Grouped report: `Docs/researches/groups/group-001697-ef3c2a5b58fc_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_fw_mips.h`
- Purpose: declares the MIPS-specific per-device firmware state.
- Important symbols/configuration: `PVR_MIPS_PT_PAGE_COUNT` and `struct pvr_fw_mips_data`, including pagetable pages, CPU mapping, DMA addresses, boot/exception DMA addresses, cache policy, and PFN mask.
- Dependencies: uses MIPS FW constants from `pvr_rogue_mips.h` and `PAGE_SIZE`.
- Integration role: `pvr_fw_device.processor_data.mips_data` points at this state so the MIPS backend can patch boot data and program remap/page-table related registers.
- Risks: page-count math depends on 4K firmware page size versus host `PAGE_SIZE`; the arrayed DMA/page bookkeeping must stay consistent with `pvr_vm_mips` code not shown here.
- Study notes: this header is the best clue that MIPS firmware boot uses a driver-built pagetable rather than the simpler shared-kernel-VM path used by META/RISC-V.
