## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h`

Partial chunk of an AMD GPU Graphics Core 11.0.3 register-offset header. The visible code is almost entirely preprocessor `#define` constants mapping symbolic register names to hexadecimal offsets, with paired `*_BASE_IDX` macros selecting a register base index, usually `0` and sometimes `1`.

Purpose: provide stable symbolic names for MMIO/register programming in AMDGPU driver code. Consumers can refer to names like `regGCVM_L2_CNTL`, `regCOMPUTE_PGM_LO`, or `regCP_HQD_ACTIVE` rather than hard-coded offsets.

Important visible register groups:

- `gc_gceadec`, `gc_gceadec2`, `gc_gceadec3`: GCEA arbitration, DRAM/IO priority, CAM, SDP credits/reserves, error/status, DSM, MAM, and miscellaneous controls.
- `gc_rmi_rmidec`: RMI control/status, XBAR config, UTCL1 controls, scoreboard, XNACK debug, redundancy.
- `gc_gcvmsharedpfdec`, `gc_gcvml2pfdec`, `gc_gcvml2vcdec`: GPU VM aperture, framebuffer/system memory ranges, L2 controls, protection fault reporting, invalidation engines, context controls, page table base/start/end addresses, and PTE cache fragment sizing.
- `gc_gcatcl2dec`, `gc_gcl2tlbpfdec`: ATC L2 and L2 TLB controls/status, cache data, translation assist request/response registers.
- `gc_gcvml2*`, `gc_gcatcl2*`, `gc_gcl2tlb*` perf blocks: perf counter low/high result registers and config/select/mode registers.
- `gc_gcvml2pspdec`, `gc_gcl2tlbpspdec`: PSP-side VM/IOMMU/MARC and translation fault/assist control registers.
- `gc_shdec`: shader program registers for PS/GS/HS/ES/LS stages, shader user data arrays, accumulators, compute dispatch/program/resource/user-data registers.
- `gc_cppdec`, `gc_cpphqddec`: command processor, ring buffer, doorbell, interrupt, queue, HQD/MQD, suspend/resume, DDID, DMA watch, and debug/status registers.
- `gc_spipdec`, `gc_spipdec2`: SPI arbitration, throttling, wave/context-save, compute queue reset, per-pipe workload percentage controls.
- `gc_tcpdec`: TCP watchpoint address/control registers.
- `gc_gdspdec`: beginning of GDS VMID base/size register table; chunk ends mid-definition.

Dependencies are implicit C preprocessor inclusion only. There are no functions, structs, includes, or local logic in this chunk. The file likely integrates with AMDGPU register access macros elsewhere that combine `reg*` offsets with `*_BASE_IDX` to address the correct hardware register aperture.

Risks and maintenance notes:

- Duplicate aliases intentionally map multiple symbolic names to the same offset, e.g. `regCOMPUTE_DESTINATION_EN_SE0` and `regCOMPUTE_STATIC_THREAD_MGMT_SE0`, `regCP_RB0_BASE` and `regCP_RB_BASE`, several `CPG_RCIU_CAM_DATA_PHASE*` names. Consumers must choose the semantic alias matching the register use.
- Offsets are hardware ABI. A wrong value or base index can program the wrong register and cause GPU hangs, VM faults, queue corruption, or broken perf/debug tooling.
- Repetitive numbered ranges are easy to corrupt manually: VM contexts `0..15`, invalidation engines `0..17`, MARC windows `0..15`, shader user data `0..31`, and queue/pipe priority blocks.
- This chunk starts and ends mid-file, so include guards, generated-file comments, surrounding address blocks, and later definitions are not visible here.

Study notes: treat this as generated ASIC register metadata, not handwritten driver behavior. When tracing usage, search for exact `reg...` names in AMDGPU source and pair them with the corresponding bitfield/mask header, since this file only gives register offsets, not field layouts or allowed values.
