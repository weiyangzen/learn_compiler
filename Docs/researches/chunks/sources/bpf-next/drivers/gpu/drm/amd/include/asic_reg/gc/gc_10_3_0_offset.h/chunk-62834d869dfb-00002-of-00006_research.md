## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`

This chunk is a generated-style AMD GPU register offset header for the GC 10.3.0 register map. It consists entirely of C preprocessor `#define` constants mapping symbolic MMIO register names to register offsets, plus paired `_BASE_IDX` constants, all visible `_BASE_IDX` values being `0`.

The file is organized by commented hardware address blocks with base addresses, including `gc_sqdec`, `gc_shsdec`, `gc_tpdec`, `gc_gdsdec`, `gc_rbdec`, GCVM blocks, shader/compute blocks, command processor blocks, SPI blocks, and HQD blocks. These comments are important navigation metadata: they group offsets by GPU subunit rather than by software subsystem.

Important symbol families visible here include:

- `mmSQ_*`, `mmSQC_*`, `mmLDS_*`: shader queue/configuration, LDS, thread trace, watchpoints, and UTCL0 controls.
- `mmSPI_*`: shader processor interpolation/config, wave lifetime/status, trap/debug, shader resource controls, arbitration, and per-stage shader program/user-data registers.
- `mmGCVM_*`, `mmGCMC_VM_*`: GPU virtual memory L2 control, protection faults, invalidate engines, context page-table base/start/end registers, aperture and framebuffer range registers.
- `mmDB_*`, `mmCB_*`, `mmCC_RB_*`, `mmGB_*`: depth/color backend, render backend redundancy/disable, address config, backend mapping.
- `mmCOMPUTE_*`: compute dispatch dimensions, program addresses, resources, VMID, user data, relaunch/wave restore, and dispatch control.
- `mmCP_*`, `mmCPC_*`, `mmCPG_*`, `mmCPF_*`: command processor ring buffers, interrupts, VMID/preemption, MQD/HQD queue state, doorbells, watchdog/watch registers, and firmware program counters.
- `mmCP_HQD_*`: hardware queue descriptor offsets for packet queue, indirect buffer, doorbell, VMID, priority, and queue control.

Several names are intentional aliases to the same offset, which consumers must treat as hardware naming compatibility rather than duplicate-definition mistakes. Examples visible in this chunk include `mmSQ_WREXEC_EXEC_HI` and `mmSQ_WREXEC_EXEC_LO` both at `0x1151`, `mmCOMPUTE_DESTINATION_EN_SE*` sharing offsets with `mmCOMPUTE_STATIC_THREAD_MGMT_SE*`, and many command processor aliases such as `mmCP_RB0_BASE`/`mmCP_RB_BASE`, `mmCP_RING_PRIORITY_CNTS`/`mmCP_ME0_PIPE_PRIORITY_CNTS`, and `mmCP_HPD_MES_ROQ_OFFSETS`/`mmCP_HPD_ROQ_OFFSETS`.

Dependencies are implicit: this header is meant to be included by AMD DRM driver code that performs register reads/writes through ASIC register accessor macros. The chunk itself has no functions, types, includes, guards, or bitfield definitions visible. It provides offsets only; field masks/shifts, access policies, sequencing, and reset values must come from other headers or driver logic not shown.

Integration role: this is ABI/binary-tooling-relevant hardware interface data. These constants bind driver code to exact register addresses for GC 10.3.0 ASICs. Incorrect values can cause writes to the wrong hardware register, faulty GPU initialization, broken scheduling/VM invalidation, or debug/performance counter corruption.

Risks and study notes:

- The chunk begins mid-definition and ends mid-symbol, so file guards and adjacent register definitions are not visible.
- Do not renumber or deduplicate aliases mechanically; shared offsets may preserve different hardware/manual names used by different driver paths.
- Repeated register ranges, especially `GCVM_CONTEXT0..15` and invalidate engine `0..17`, should be studied as structured register banks even though they are emitted as flat macros.
- `_BASE_IDX` is consistently `0` here, but callers may still depend on the paired macro naming convention.
- This header contains offsets, not byte addresses necessarily; driver access macros may apply scaling or base selection outside this file.
