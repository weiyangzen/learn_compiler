## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`

This chunk is a generated-style C preprocessor register-offset map for AMD GC 12.1.0 graphics hardware. It contains only `#define` constants: register symbolic names mapped to numeric offsets, plus paired `*_BASE_IDX` constants selecting a register base/index domain. No functions, structs, includes, or executable logic are visible.

Important symbol groups visible:

- `regSDMA1_*`: SDMA1 queue, VM context, MCU, instruction-cache, performance counter, and power/control registers.
- `regGRBM_*`: graphics register bus manager control/status, reset, interrupt, trap, scratch, error, and indexing registers.
- `regCP_*`, `regCPC_*`, `regCPF_*`, `regCPG_*`: command processor, ring buffer, queue, interrupt, doorbell, DMA watch, HQD/MQD, preemption, VMID, and debug/status registers.
- `regCOMPUTE_*`: compute dispatch setup, program address/resources, dimensions, thread counts, user data registers `0..31`, relaunch, wave restore, and static thread management.
- `regGC_CAC_*`, `regGC_EDC_*`, `regDIDT_*`, `regPCC_*`, `regPWRBRK_*`: power/thermal/current accounting, throttling, weighted activity, and stall-pattern controls.
- `regGC_EA_CPWD_*`, `regGCR_*`: fabric/cache/request path controls, error injection/logging, PIO/NHTOE, and target control.
- `regCP_MES_*`, `regCP_MEC_RS64_*`: MES/MEC RS64 firmware-visible registers, including program counters, trap vectors, RISC-style machine CSRs, timers, interrupt data, local apertures, and general-purpose registers.

Configuration pattern: comments divide the file by hardware `addressBlock` and show a hardware base address, while each register macro gives the per-block offset used by driver code. `*_BASE_IDX` is either `0` or `1` in this chunk and appears to distinguish which base table/domain consumers should use.

There are many intentional aliases where different symbolic names share the same offset, for example `regCP_RB0_RPTR`/`regCP_RB_RPTR`, `regCP_HQD_DMA_OFFLOAD`/`regCP_HQD_OFFLOAD`, `regCOMPUTE_DESTINATION_EN_SE*`/`regCOMPUTE_STATIC_THREAD_MGMT_SE*`, and several `_LO` aliases for legacy/non-suffixed names. Consumers must treat these as alternate names for the same hardware register, not independent storage.

Dependencies are entirely preprocessor-level. This header is meant to be included by AMD GPU driver code or generated register-access helpers that combine `reg...` offsets with the matching `BASE_IDX`. The visible chunk itself depends on no other declarations.

Integration role: this file is hardware ABI/binary-tooling relevant. These constants encode the driver’s contract with GC 12.1.0 MMIO/register programming. Ring setup, dispatch submission, queue scheduling, performance counters, firmware control, and error/debug tooling can all depend on these exact numeric values.

Risks:

- The provided view starts and ends mid-file, so surrounding guards, includes, and adjacent definitions are unavailable.
- A malformed-looking first line, `CMD_DATA3_BASE_IDX 0`, is likely a chunk boundary artifact because the leading `#define reg...` portion is missing.
- Manual edits are high risk: a wrong offset or `BASE_IDX` can redirect MMIO accesses to unrelated hardware state.
- Alias definitions can confuse audits or generated tooling if duplicate offsets are treated as conflicts.
- PF/VF and `pfonly` blocks imply privilege-sensitive registers; using the wrong register set in virtualization paths could be unsafe.

Study notes: read this as a register database, not handwritten logic. The key learning path is to track one subsystem prefix at a time, understand its address block, note aliases, then find consumers that pass these macros into register read/write helpers.
