## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/lsdma/lsdma_7_0_0_sh_mask.h`
Purpose: versioned bitfield dictionary for LSDMA 7.0.0 registers. It is an ABI-facing hardware description header: every register field is exposed as `__SHIFT` and `__MASK` macros for driver code that packs, extracts, and tests register values.

Important symbols/configuration: the file is broad, covering firmware (`LSDMA_UCODE_*`, checksum), engine control/status (`LSDMA_CNTL`, `LSDMA_STATUS*`, `LSDMA_FREEZE`, `LSDMA_INT_CNTL`, `LSDMA_EXCEPTION_STATUS`), VM/TLB plumbing (`LSDMA_UTCL1_*`, XNACK, invalidate, timeout, page config), PIO copy path (`LSDMA_PIO_*`), performance/ECC/debug (`LSDMA_PERFCNT_*`, `LSDMA_ECC_CNTL`, `LSDMA_ERROR_LOG`, `LSDMA_EDC_COUNTER*`), and two queue contexts (`LSDMA_QUEUE0_*`, `LSDMA_QUEUE1_*`) with ring buffer, IB, doorbell, CSA, preemption, watermark, and mid-command state. Queue0/Queue1 definitions are structurally parallel, which is a good clue for how higher-level queue programming is expected to scale.

Dependencies: this header is only field metadata; it depends on companion offset/address headers and MMIO register access helpers elsewhere in the AMDGPU stack. The macros are designed to be consumed by common bitfield helpers or open-coded shift/mask operations.

Integration role: central low-level contract between the driver and LSDMA 7.0.0 hardware. Any queue setup, doorbell programming, fault handling, PIO copy, power gating, or status polling logic for this IP version will rely on these constants.

Risks: highly version-sensitive and likely generated, so accidental reuse with a different LSDMA revision is dangerous. Reserved-bit fields are common; writing whole words instead of field-updating can corrupt undocumented behavior. Several fields encode aligned addresses via shifted masks (`*_ADDR_LO`, `*_OFFSET`), so forgetting the implicit alignment will produce bad programming. The PIO/queue/control blocks are dense enough that similar names across queue0/queue1 invite copy/paste mistakes.

Study notes: read this by subsystem rather than top-to-bottom. The most actionable clusters are `LSDMA_STATUS*` for observability, `LSDMA_QUEUE[01]_*` for submission flow, `LSDMA_UTCL1_*` for VM fault/XNACK behavior, and `LSDMA_PIO_*` for direct programmed copies. Comparing the 7.0.0 PIO block here against 7.1.0 immediately shows where later silicon changed semantics.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/lsdma/lsdma_7_1_0_offset.h`
Purpose: minimal register address map for the LSDMA 7.1.0 PIO programming subset.

Important symbols/configuration: it defines offsets for `regLSDMA_PIO_SRC_ADDR_LO/HI`, `regLSDMA_PIO_DST_ADDR_LO/HI`, `regLSDMA_PIO_COMMAND`, `regLSDMA_PIO_CONSTFILL_DATA`, `regLSDMA_PIO_CONTROL`, and `regLSDMA_PIO_STATUS`. Every register also has `*_BASE_IDX` set to `0`, indicating a single base block in this view.

Dependencies: meant to be paired with the 7.1.0 shift/mask header for field encoding/decoding. Driver code still needs surrounding MMIO infrastructure and any register base address definitions not shown here.

Integration role: this is the addressing half of the LSDMA 7.1.0 PIO ABI. It lets code reach the right MMIO slots, while the companion mask header defines the bit layout inside each slot.

Risks: the file is intentionally sparse; it only covers PIO registers, so code must not assume it is a full LSDMA 7.1.0 map. Because the offsets are versioned, mixing them with 7.0.0 field macros or control flow would silently misprogram hardware.

Study notes: treat this as a thin companion table, not as logic. The key research question is how callers combine these offsets with `lsdma_7_1_0_sh_mask.h` to issue PIO copies or constant fills.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/lsdma/lsdma_7_1_0_sh_mask.h`
Purpose: field definitions for the LSDMA 7.1.0 PIO subset. Unlike the 7.0.0 header, this file only describes the programmed-I/O copy path and status register.

Important symbols/configuration: `LSDMA_PIO_STATUS` exposes FIFO depth/progress plus error bits, including a new `ERROR_REQ_DROP` field. `LSDMA_PIO_COMMAND` is notably simplified to `COUNT`, `RAW_WAIT`, and `CONSTANT_FILL`; the 7.0.0 source/destination location and increment-control bits are absent here. Address registers remain plain 32-bit halves, and `LSDMA_PIO_CONTROL` still carries VMID/GPA/SYS/GCC/SNOOP/reuse/compression attributes for source and destination.

Dependencies: this is meant to be used with `lsdma_7_1_0_offset.h`. Any code using these macros also depends on shared register access helpers and on callers understanding the command model differences from earlier IP.

Integration role: defines the bit-level contract for PIO operations on LSDMA 7.1.0. It is the critical translation layer from driver intent into register programming and status decoding.

Risks: compatibility drift versus 7.0.0 is the main hazard. Status bit positions moved (`ERROR_INVALID_ADDR` begins at bit 11 here, not bit 8 as in 7.0.0), `CMD_PROCESSING` widened, and the command register layout changed materially. Reusing 7.0.0 decoding or command composition would yield incorrect error interpretation or malformed commands.

Study notes: this file is best read as a delta against 7.0.0. The safe takeaway is that 7.1.0 PIO command/status handling needs its own version-specific code path even if the address/control register shapes still look familiar.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_default.h`
Purpose: reset/default-value table for MMHUB 1.0 register blocks. This is not executable logic; it captures the expected power-on or default programmed state for many MMHUB subsystems.

Important symbols/configuration: the file is organized by address block comments. `mmhub_dagbdec` covers DAGB read/write client routing, burst/lazy timers, VC control, credits, FIFOs, and perf counters for `DAGB0` and `DAGB1`. `mmhub_ea_mmeadec` covers DRAM/IO client-to-group mapping, urgency/aging/queuing policy, address decode/bank/hash configuration, SDP arbitration, EDC/DSM, and clock gating for `MMEA0` and `MMEA1`. Later sections define defaults for power control (`PCTL*`), VM L1/L2 TLB and ATC caches (`mmATC_L2_*`, `mmVM_L2_*`), VM contexts 0-15, invalidate engines 0-17, page table base/start/end registers, virtualization/shared-hub registers, and MMIO/system aperture placement.

Dependencies: consumed by MMHUB init, validation, bring-up, or golden-register checking code elsewhere. It pairs conceptually with separate offset and mask headers that define where these registers live and how their fields are interpreted.

Integration role: provides the baseline configuration contract for MMHUB hardware blocks. Driver code can use these constants to seed hardware, verify expected defaults after reset, or encode per-ASIC “golden settings” logic.

Risks: these are raw constants with no semantic explanation in-file, so misuse is easy if code assumes they are universally safe to write back unchanged. The data is extremely ASIC- and block-specific; transplanting defaults across MMHUB revisions would be unsafe. Large repeated tables for contexts, invalidate engines, and mirrored instances (`0`/`1`) also make omission or wrong-index bugs likely in any consuming loop code.

Study notes: start from the address block boundaries; each block corresponds to a distinct hardware unit. For understanding VM bring-up, the most relevant clusters are `mmVM_L2_*`, `mmVM_CONTEXT*_*`, and `mmVM_INVALIDATE_ENG*_*`. For fabric/arbitration behavior, focus on `DAGB*` and `MMEA*` defaults, especially burst, credit, urgency, and mapping tables.
