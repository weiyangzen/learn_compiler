# Chunk Research: chunk_2fcca1816196_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/vega10_enum.h`
Line range: 21531-22532

## Scope

This chunk is the final section of the generated Vega10 enum header. It starts inside the tail of the `RMIPerfSel` enum and then contains complete definitions for `IH_PERF_SEL`, `SEM_PERF_SEL`, `SDMA_PERF_SEL`, `ROM_SIGNATURE`, and three XDMA enum groups before closing the `_vega10_ENUM_HEADER` include guard.

The content is data-only C header surface: enum tags, enum typedef names, enumerator constants, one `#define`, section comments, and the final `#endif`. There are no functions, structs, inline helpers, register accessors, or executable statements in this range.

## APIs And Data Defined

- `RMIPerfSel` tail, lines 21531-21652: completes the RMI performance selector enum with values `0x6f` through `0xe7`. Visible selectors cover remaining RMI/RB 32-byte read-return valid/NACK signals, RMI-to-TC write/read requests by client ID, TC-to-RMI return-valid signals, UTCL1/UTC request and busy signals, probe/fault/XNACK/PRT/latency FIFO signals, TCIW/skid/reorder FIFO activity, ready/return handshake combinations across XBAR/probegenerator/demux/formatter/consumer paths, and early write-ack selectors by client ID/NACK.
- `IH_PERF_SEL`, lines 21662-22175: defines interrupt handler performance selector encodings from `0x00000000` to `0x000001ff`. It includes base cycle/idle/input/buffer counters, ring buffer 0-2 full/overflow/write-pointer/read-pointer/wrap events, MC write events, BIF line 0 edge events, per-VF variants for RB0/RB1/RB2 status, per-client interrupt selectors for clients 0-31, and many explicit `ReservedNNN` placeholders.
- `SEM_PERF_SEL`, lines 22185-22360: defines semaphore performance selectors from `0x00000000` to `0x000000ad`. It covers request-signal and request-wait sources for SDMA, UVD, VCE, ACP, ISP, VP8, CPG, CPC immediate queues, CPC offline engines E0-E31, CPC poll-wait counters for CPC1/CPC2 offline engines, memory-controller request/return events, and ATC request/return/XNACK/invalidation events.
- `SDMA_PERF_SEL`, lines 22370-22461: defines SDMA performance selectors. The low range covers idle, ring/indirect-buffer command status, SRBM register sends, MC read/write status, semaphore and interrupt request/response events, packet count, copy-engine events, queue/context/doorbell events, L1/ATCL2 invalidation and XNACK/ACK events, and DMA L1/MC send events. It intentionally skips some numeric slots and ends with tag-delay counters at `0xfe` and `0xff`.
- `ROM_SIGNATURE`, line 22471: defines the SMUIO ROM signature constant as `0x0000aa55`.
- `ENUM_XDMA_LOCAL_SW_MODE`, lines 22481-22485: defines three local surface swizzle/tile modes: 256B display swizzle, 64KB display swizzle, and 64KB display swizzle with an extra `_X` variant.
- `ENUM_XDMA_SLV_ALPHA_POSITION`, lines 22495-22500: defines slave-side alpha byte lane positions `7_0`, `15_8`, `23_16`, and `31_24`.
- `ENUM_XDMA_MSTR_ALPHA_POSITION`, lines 22510-22515: defines the same alpha byte lane positions for the XDMA master side.
- `ENUM_XDMA_MSTR_VSYNC_GSL_CHECK_SEL`, lines 22521-22528: defines master-side VSYNC/GSL pipe selectors for pipes 0-5.

## Control Flow

There is no runtime control flow in this chunk. The only ordering that matters is C declaration order and numeric enum value assignment, and every visible enumerator has an explicit integer value.

Consumers use these names as compile-time constants when programming hardware perf-counter selectors, interpreting generated register fields, or selecting XDMA/SMUIO encodings. Any behavioral effect is indirect: a driver writes one of these numeric values into a register field defined elsewhere, and the hardware interprets the selector.

## State And Data Effects

- This chunk introduces no mutable state and performs no memory or MMIO access by itself.
- The constants can affect hardware state when used by callers to program performance-monitor selector registers, SDMA/SEM/IH perf counters, RMI/UTCL1/ATC-related counters, ROM signature checks, or XDMA format/control fields.
- The `IH_PERF_SEL` reserved enumerators preserve numeric spacing up to `0x1ff`. Their names are part of the C enum namespace even though they represent unavailable hardware selector slots.
- The enum tags, typedef names, and enumerator names all live in normal C header scope. Including this header exposes a large global symbol set rather than a namespaced object.
- The final `#endif` at line 22531 closes the file-level include guard, so this chunk also terminates the public header boundary.

## Dependencies

- Direct include users of `vega10_enum.h` in this tree include GFX9/Vega AMDGPU and KFD code such as `amdkfd/kfd_device_queue_manager_v9.c`, `amdgpu/gfx_v9_0.c`, `amdgpu/gfx_v9_4_3.c`, `amdgpu/gmc_v9_0.c`, `amdgpu/nbio_v6_1.c`, `amdgpu/nbio_v7_0.c`, `amdgpu/mmhub_v1_0.c`, `amdgpu/mmhub_v1_7.c`, `amdgpu/mmhub_v1_8.c`, `amdgpu/mmhub_v9_4.c`, `amdgpu/gfxhub_v1_0.c`, `amdgpu/gfxhub_v1_2.c`, `amdgpu/athub_v1_0.c`, and `amdgpu/amdgpu_amdkfd_gfx_v9.c`.
- The actual register fields that accept these selector values are not defined in this chunk. They are expected to come from matching Vega10 register offset and shift/mask headers plus the AMDGPU MMIO helper code that writes selected values into hardware registers.
- Similar enum names and some identical enumerator names appear in other ASIC-generation headers such as `navi10_enum.h`, `soc21_enum.h`, `soc24_enum.h`, and `include/asic_reg/oss/*_enum.h`. Those are cross-generation analogs, not interchangeable dependencies.
- The chunk depends on preceding lines for the opening include guard and the beginning of `RMIPerfSel`; this range is not a standalone compilable header fragment.

## Risks And Invariants

- Numeric encodings are the primary invariant. Changing one value silently changes the hardware event or mode selected by consumers.
- The visible line range starts mid-`RMIPerfSel`; any per-enum analysis must merge with earlier chunks to reconstruct the complete selector table and confirm there are no accidental duplicates or gaps beyond those intentionally generated.
- `ReservedNNN` entries in `IH_PERF_SEL` are intentional placeholders. Removing or renumbering them would change subsequent symbolic values and may also break code that expects complete reserved slots.
- Common enum names such as `IH_PERF_SEL`, `SEM_PERF_SEL`, and `SDMA_PERF_SEL` are reused across multiple ASIC headers. Including multiple generation enum headers in one C translation unit can create tag, typedef, or enumerator collisions unless guarded by build structure.
- Some visible sequences have intentional numeric gaps, especially `SDMA_PERF_SEL` between `0x15` and `0x18`, `0x23` and `0x25`, `0x2b` and `0x2e`, `0x32` and `0x33`, and the jump from `0x5e` to `0xfe`. Gap-filling by hand would be unsafe without the ASIC source database.
- `ROM_SIGNATURE` is a plain macro with a generic name. It may conflict if multiple ASIC enum headers defining the same macro are included together.
- The final include-guard close is part of the chunk. Any generated merge or split must preserve exactly one matching `#endif` for `_vega10_ENUM_HEADER`.

## Unresolved Cross-Chunk References

- Lines before 21531 contain the `RMIPerfSel` typedef opening and earlier RMI selector values, including the first entries in the `RMI_RB_32BRDRET_VALID_*` family that this chunk continues.
- Earlier chunks also contain the header prologue, include guard definition, and all preceding Vega10 enum blocks needed to understand global name-collision risk across the full file.
- The register fields that consume `RMIPerfSel`, `IH_PERF_SEL`, `SEM_PERF_SEL`, `SDMA_PERF_SEL`, `ROM_SIGNATURE`, and XDMA constants are outside this chunk in other generated Vega10 register headers and driver implementation files.
- The generator or authoritative ASIC register database is not visible here, so the reason for reserved slots, numeric gaps, and cross-generation differences cannot be proven from this chunk alone.
