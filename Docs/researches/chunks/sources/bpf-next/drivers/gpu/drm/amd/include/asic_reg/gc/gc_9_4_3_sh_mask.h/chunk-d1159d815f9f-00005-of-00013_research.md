## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`

This chunk is a generated AMD GPU register bitfield mask header for GC 9.4.3 hardware. It contains only preprocessor constants: `*_SHIFT` bit offsets and `*_MASK` bit masks for memory-management, VM invalidation, cache/TLB, and EDC/ECC-related registers. There is no executable logic in this view.

Important symbol groups visible here:

- `VM_CONTEXT0_CNTL` through `VM_CONTEXT15_CNTL`: identical per-VMID control fields for enabling contexts, page-table depth/block size, retry behavior, and fault interrupt/default behavior for range, dummy page, PDE0, valid, read, write, execute, and secure faults.
- `VM_CONTEXTS_DISABLE`: one disable bit per VM context 0-15.
- `VM_INVALIDATE_ENG0_*` through `VM_INVALIDATE_ENG17_*`: per-invalidation-engine semaphore, request, acknowledge, and address-range fields. Request fields include per-VMID invalidation mask, flush type, L2 PTE/PDE invalidation controls, L1 PTE invalidation, fault-status-address clearing, and request logging.
- `VM_CONTEXT*_PAGE_TABLE_BASE_ADDR_*`, `START_ADDR_*`, `END_ADDR_*`: per-context page-table base and virtual page range split into low/high registers.
- `MC_VM_*`: memory-controller VM aperture, framebuffer, DRAM, HBM, XGMI LFB, host mapping, PCI/MMIO, and steering fields.
- `L2TLB_TLB0_STATUS` and `UTC_GPUVA_VMID_TRANSLATION_ASSIST_*`: L2 TLB status plus translation-assist request/response fields including address, VMID, VFID, permissions, fragment size, memory type, ACK/NACK, and request bit.
- `TCP_*`, `TCI_*`, `TCC_*`, `TC_CFG_*`: texture/cache pipeline control and status fields, cache channel steering, address hashing, L1/L2 load/store/atomic policy registers, volatile policy bits, and EDC error-reporting registers.
- `*_UE_EDC_*` and `*_CE_EDC_*`: uncorrectable/correctable error status fields for TCP/TCI, including ECC/parity flags, valid bits, error info, counts, poison, address, and memory ID.

Dependencies are purely textual: consumers must include this header and use the macros with matching register address definitions from adjacent generated AMD ASIC headers. These masks are ABI/hardware-interface relevant because incorrect constants would program or decode the wrong MMIO bits.

Integration role: this file lets AMDGPU driver code build register values and extract fields without hard-coding numeric bit positions. It is especially relevant to VM setup, page-table invalidation, fault handling, cache/TLB configuration, and hardware error reporting.

Risks and caveats:

- The chunk begins mid-definition (`...TUS_HI__ERR_INFO_MASK`) and ends mid-`TCC_CTRL2`; the full file context is unavailable.
- Repeated per-context/per-engine definitions are easy to mistype if edited manually; this looks generated and should generally be regenerated from source register specs.
- Several fields are security/stability sensitive: VM fault defaults, secure protection fault bits, invalidation acknowledgements, and page-table address masks.
- `L`-suffixed masks should be used with appropriately sized unsigned values to avoid sign/width surprises in expressions.

Study notes: read this as a hardware register schema, not normal C logic. The naming convention is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`; pairing those with register address macros elsewhere gives the complete MMIO programming model.
