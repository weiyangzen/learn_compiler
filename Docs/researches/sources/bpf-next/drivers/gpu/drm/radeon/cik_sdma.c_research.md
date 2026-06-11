# Research: sources/bpf-next/drivers/gpu/drm/radeon/cik_sdma.c

Source group: `group-001775-db5efca7d102`
Grouped report: `Docs/researches/groups/group-001775-db5efca7d102_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/cik_sdma.c`
- Implements CIK system-DMA engine support: ring pointer management, IB submission, fences/semaphores, engine halt/resume, microcode loading, VRAM copy acceleration, ring/IB self-tests, lockup detection, and VM page-table updates via SDMA packets.
- Core functions are `cik_sdma_get_rptr/get_wptr/set_wptr`, `cik_sdma_ring_ib_execute`, `cik_sdma_fence_ring_emit`, `cik_sdma_enable`, `cik_sdma_resume/fini`, `cik_copy_dma`, `cik_sdma_ring_test`, `cik_sdma_ib_test`, `cik_sdma_vm_*`, and `cik_dma_vm_flush`.
- Dependencies are extensive but visible: `radeon.h` structures/helpers, firmware parsing via `radeon_ucode.h`, ASIC metadata via `radeon_asic.h`, trace/logging, CIK declarations from `cik.h`, and register/opcode macros from `cikd.h`. It also relies on `RREG32/WREG32`, writeback buffers, fence/sync APIs, and Linux firmware endian helpers.
- Integration role is the executable backend for asynchronous DMA on CIK: it wires the generic ring/fence/VM subsystems to CIK-specific packet formats and register programming.
- Notable configuration/protocol details include 8-DW IB alignment, 32-byte IB base alignment, 0x1fffff copy chunking, optional writeback-backed RPTR reads, and special handling for new versus legacy SDMA firmware formats.
- Risks are visible in the implementation: compute SDMA queue support is stubbed out (`cik_sdma_rlc_stop/resume` are `XXX todo`), suspend/shutdown uses a “big hammer” SDMA soft reset workaround, the code is packed with hardware magic constants, and VM helpers depend on exact packet sizing/alignment.
- Study note: the VM update helpers are a good entry point for understanding how the driver uses SDMA beyond memcpy; the microcode loader shows the firmware ABI split between old raw blobs and structured headers.
