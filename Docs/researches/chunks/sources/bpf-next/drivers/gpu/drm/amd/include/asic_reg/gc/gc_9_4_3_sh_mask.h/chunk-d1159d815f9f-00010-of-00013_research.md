## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`

Partial chunk of an AMD GPU register bitfield header for GC 9.4.3. The file defines C preprocessor macros for register field shifts and masks, using a consistent naming pattern:

`REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.

Purpose: provide symbolic bit layout definitions for low-level AMDGPU register programming, especially for graphics command processor, color buffer, shader tracing, GDS, performance counters, and error-status registers. No functions, structs, includes, or executable logic are visible in this chunk.

Important visible areas:

- `CB_COLOR3` through `CB_COLOR7`: color buffer render target fields for base addresses, metadata bases, DCC control, CMASK/FMASK, view, format info, attributes, clear words, and compression controls.
- `CP_*`: command processor registers for EOP completion, fences, stream-out, primitive counters, pipe stats, scratch registers, DMA, coherent cache actions, indirect buffers, semaphores, append buffers, and draw/dispatch/index addresses.
- `CP_COHER_*` and `CP_ME_COHER_*`: cache coherency control/status definitions, including TC/CB/DB/SQ cache actions and base/size fields in 256-byte units.
- `SQ_THREAD_TRACE_*`: shader thread trace buffer control, masks, modes, status, write pointer, token masks, and userdata registers.
- `GDS_*`: Global Data Share read/write, atomic, GWS resource, and OA control fields.
- `GC_CANE_*`: CANE error status and correctable/uncorrectable error reporting fields, including ECC/parity flags, address-valid bits, memory ID, and counters.
- `*_PERFCOUNTER*_LO/HI` and `*_PERFCOUNTER*_SELECT`: performance counter data and selection fields for CP, GRBM, WD, IA, VGT, PA, SPI, SQ, SX, GDS, texture/cache blocks, CB/DB/RLC/RMI, ATC L2, VM L2, and L2 TLB.

Dependencies are implicit: consumers must pair these masks with the matching register address definitions elsewhere, likely another generated ASIC register header. The macros are intended for C code that composes MMIO register values via shifts, masks, and register read/modify/write helpers. This chunk itself has no direct dependency statements.

Integration role: this is ABI/binary-tooling-relevant hardware interface data. Values encode hardware-visible bit positions, register widths, address alignment requirements, and status/control semantics. Driver code using these macros must preserve exact numeric values; changing them changes how the kernel programs GPU hardware.

Risks:

- Many fields use full-width masks such as `0xFFFFFFFFL`; callers must ensure correct integer width and avoid sign/extension surprises when combining with wider types.
- Address fields often start at bit `0x2`, `0x3`, or `0x5`, indicating alignment requirements. Passing unaligned addresses would silently lose low bits when masked.
- Several `_HI` address fields expose only `0x0000FFFFL` or `0x000000FFL`, so address construction must match the hardware address-width convention.
- Repeated register families differ subtly. For example, some perf counter high registers are full 32-bit masks while `PA_SU_PERFCOUNTER*_HI` uses `0x0000FFFFL`.
- Some fields are marked `OBSOLETE`, `UNUSED`, `RESERVED`, or `HW_USE_ONLY`; driver code should avoid treating those as ordinary software-controlled fields.
- The visible chunk begins and ends mid-file, so header guards, generator provenance, register address companions, and any helper macros are not visible here.

Study notes:

- Read this as generated hardware metadata, not handwritten logic.
- The safest way to understand a field is to group by prefix: `CB_` color buffer, `CP_` command processor, `SQ_` shader queue/thread trace, `GDS_` global data share, `GC_CANE_` error handling, and `*_PERFCOUNTER*` performance monitoring.
- For register programming, masks define legal bit ranges; shifts define packing positions. Values should generally be masked before OR-ing into a register word.
- Address-like fields named `BASE_256B`, `COHER_SIZE_256B`, or similar imply units rather than raw bytes.
