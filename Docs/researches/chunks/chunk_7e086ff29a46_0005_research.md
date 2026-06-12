# Chunk Research: chunk_7e086ff29a46_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`
Line range: 9973-12442

## Scope

This chunk is a generated-style AMD GC 10.3.0 register offset header slice. It contains preprocessor constants only: 2,434 visible `#define` lines, split evenly between 1,217 register-offset macros and 1,217 matching `_BASE_IDX` macros. There are no functions, structs, enums, storage objects, or executable statements in this range.

The range starts inside the preceding `gc_hypdec` address block and then defines several hypervisor, VM, PSP, and SDMA address blocks. It ends inside the `gc_sdma3_sdma3dec` block while defining `mmSDMA3_RLC5_*`, so the SDMA3 RLC channel family continues in a following chunk.

## APIs And Data Defined

The exported API is a macro namespace consumed by AMDGPU/SOC15 register access helpers. Each `mm...` macro provides a register offset, and each adjacent `..._BASE_IDX` macro selects the MMIO base aperture index used by the access layer.

Major address blocks and register families in this chunk:

- Lines 9973-10268 continue `gc_hypdec` from base address `0x3e000`, using base index `1`. The visible tail includes CP microcode access aliases, instruction/data-cache base and operation registers for PFP/ME/CE/CPC/MES, MES local aperture and bounds registers, GRBM SR/CAM controls, RLC GPU IOV scheduling/control/status registers, RLC microcode and scratch/IRAM/DRAM/ARAM windows, and RLC GPU IOV SDMA status/busy status for SDMA0 through SDMA7.
- Lines 10271-10310 define `gc_sdma0_sdma0hypdec` at base address `0x3e200`, base index `1`. The block exposes SDMA0 hypervisor-visible microcode, VM context, active function, virtual reset, VF enable, context/public register typing, VM control, and broadcast microcode address/data registers.
- Lines 10313-10348 define `gc_sdma1_sdma1hypdec` at base address `0x3e280`, base index `1`, with the same SDMA hypervisor pattern as SDMA0 except no visible broadcast microcode pair in this chunk.
- Lines 10351-10386 define `gc_sdma2_sdma2hypdec` at base address `0x3e300`, base index `1`, again covering SDMA2 hypervisor microcode, VM context, active function, reset, VF enable, context/public register typing, and VM control.
- Lines 10389-10424 define `gc_sdma3_sdma3hypdec` at base address `0x3e380`, base index `1`, with the same SDMA3 hypervisor-visible register set.
- Lines 10427-10548 define `gc_gcvmsharedhvdec` at base address `0x3ea00`, base index `1`. This block includes `GCMC_VM_FB_SIZE_OFFSET_VF0` through `VF31`, GCVM IOMMU MMIO/control/performance registers, four MARC base/reloc/length low/high windows, and `GCMC_VM_XGMI_GPUIOV_ENABLE`.
- Lines 10551-10562 define `gc_pspdec` at base address `0x3f000`, base index `1`, containing PSP-facing debug/security and firewall first-violation address registers: `CPG_PSP_DEBUG`, `CPC_PSP_DEBUG`, `GRBM_SEC_CNTL`, `RLC_FWL_FIRST_VIOL_ADDR`, and `RLC_SRM_FWL_FIRST_VIOL_ADDR`.
- Lines 10565-10598 define `gc_gcvml2pspdec` at base address `0x3f700`, base index `1`, covering GCVM L2 ID controls/status, translation bypass by VMID, GPU-host translation enable, and GPUVA/VMID translation-assist request/response low/high registers.
- Lines 10601-11639 define `gc_sdma2_sdma2dec` at base address `0x70000`, base index `2`. This is a full SDMA2 public/engine register map slice: global timestamps, power/clock/control/status, UTCL1/TLBI/translation controls, atomics, error/status/counter registers, queue reset, and repeated queue contexts for GFX, PAGE, and RLC0 through RLC7.
- Lines 11643-12442 start `gc_sdma3_sdma3dec` at base address `0x71000`, base index `2`. It mirrors SDMA2 with offsets shifted by `0x0400`, covering SDMA3 global/engine registers, GFX queue, PAGE queue, RLC0 through RLC4, and the beginning of RLC5 through `mmSDMA3_RLC5_IB_RPTR`.

Notable aliasing in the visible macros:

- CP microcode registers expose both hypervisor-prefixed and legacy/non-hypervisor names at the same offsets, such as `mmCP_HYP_MEC1_UCODE_ADDR` and `mmCP_MEC_ME1_UCODE_ADDR` at `0x581a`.
- MES instruction/data cache and memory-base names alias each other: for example `mmCP_MES_IC_BASE_LO` and `mmCP_MES_MIBASE_LO` both map to `0x5850`, while `mmCP_MES_DC_BASE_LO` and `mmCP_MES_MDBASE_LO` both map to `0x5854`.
- GRBM CAM names expose both normal and hypervisor aliases at offsets `0x5a04-0x5a06`.

## Control Flow

There is no runtime control flow in this chunk. There are also no visible preprocessor conditionals, include directives, or file-guard transitions inside the requested range.

The ordering is register-database order. Address block comments divide the constants by hardware aperture, then each block lists offsets in increasing register order with a fixed adjacent `_BASE_IDX` for each offset macro. Runtime sequencing, polling, locking, and error handling are entirely in the AMDGPU code that includes this header and uses these offsets.

## State And Data Effects

This header slice has no direct state effects. It does not read or write MMIO, allocate memory, change driver state, or synchronize with hardware.

The constants indirectly describe hardware state touched elsewhere:

- CP and RLC microcode address/data registers are used for firmware loading, inspection, or validation paths.
- RLC GPU IOV and SDMA hypervisor registers describe virtualization state: VF enablement, active function ID, VM contexts, scheduling, doorbell state, virtual reset requests, and interrupt force/clear/status controls.
- GCMC/GCVM shared HV and PSP-facing registers describe VM aperture sizing, MARC relocation/length windows, translation controls, XGMI GPU IOV enablement, firewall violation reporting, and translation-assist request/response mailboxes.
- SDMA2 and SDMA3 public blocks describe queue state and engine control for GFX, PAGE, and RLC queues: ring base/read/write pointers, write-pointer polling, indirect-buffer base/size/read pointers, doorbells, status, preemption, context save-area addresses, AQL controls, minor pointer updates, mid-command capture data, timestamps, queue reset, UTCL1/TLBI controls, atomics, and error/status counters.

The `_BASE_IDX` values are part of the state-addressing contract. The hypervisor/VM/PSP blocks in this chunk use base index `1`; full SDMA2/SDMA3 engine blocks use base index `2`. Mixing those base indexes would target a different MMIO aperture even if the numeric register offset appears valid.

## Dependencies

Visible and inferred dependencies:

- `gc_10_3_0_sh_mask.h` is the matching shift/mask companion for bit fields of many registers named here. This offset header only defines addresses and base indexes.
- AMDGPU register access macros such as `RREG32`, `WREG32`, and SOC15-family helpers depend on the `mm...` and `_BASE_IDX` naming convention to compute addresses.
- AMDGPU CP/RLC/SDMA/GCVM/PSP code consumes these constants for firmware loading, queue programming, virtualization setup, reset, interrupt, doorbell, memory-management, and diagnostic paths.
- The generated register database and ASIC documentation are external dependencies. This source file alone cannot prove that an offset matches the silicon register map.
- Adjacent chunks are required for the beginning of `gc_hypdec` and the end of `gc_sdma3_sdma3dec`.

## Risks And Invariants

- Boundary risk: line 9973 starts mid-`gc_hypdec`; earlier CP PFP/ME/CE microcode definitions and the address-block comment are before this chunk.
- Boundary risk: line 12442 ends mid-`mmSDMA3_RLC5_*`; the rest of RLC5 and later SDMA3 RLC channel definitions are in the next chunk.
- The SDMA2 and SDMA3 public blocks are highly repetitive. SDMA3 mostly mirrors SDMA2 at a `0x0400` offset delta, and each RLC channel advances in a regular `0x58`-sized pattern. A single generated offset error could be hard to spot by inspection.
- Queue register groups must preserve internal ordering: ring base, read pointer, write pointer, polling address, IB controls, doorbell, status, CSA, preempt, AQL, and mid-command registers are used together by queue-management code.
- Some register names are aliases for the same numeric offset. Consumers must not assume unique macro names imply distinct hardware registers.
- Hypervisor-visible SDMA blocks use base index `1`, while full SDMA engine blocks use base index `2`; code generation or manual edits that copy names across these families could silently address the wrong aperture.
- The register namespace is global after inclusion. Including incompatible GC version offset headers in one translation unit risks macro redefinition or accidental use of the wrong ASIC revision.
- The header has no type checking. Consumers can pass any offset macro to any access helper unless higher-level code enforces the correct block, instance, and base index.

## Unresolved Cross-Chunk References

- The start of `gc_hypdec`, including the address-block declaration and earlier CP microcode aliases, is outside this chunk.
- Bit-level meanings for most registers require the matching `gc_10_3_0_sh_mask.h` file and AMD register documentation.
- Runtime users that determine whether a given register is read-only, write-only, privileged, reset-sensitive, or requires polling are outside this header.
- The SDMA3 RLC5 channel is incomplete here; after `mmSDMA3_RLC5_IB_RPTR` at line 12442, the remaining RLC5 IB/base/status/preempt/AQL/mid-command registers must be resolved in the next chunk.
- Any per-ASIC differences between GC 10.3.0 and neighboring GC versions are not visible from this isolated range.
