# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_meta.h

Source group: `group-001699-e34e595d1199`
Grouped report: `Docs/researches/groups/group-001699-e34e595d1199_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_meta.h`
- Purpose: META firmware-processor support header covering register definitions, core-register access macros, META loader record formats, segmented MMU setup, bootloader defaults, stack/coremem layout, and META compatibility constants.
- Important symbols: register address macros (`META_CR_*`), core-register access composition (`META_CR_CORE_REG`, `SP_ACCESS`, `PC_ACCESS`), loader structs (`rogue_meta_ldr_*`) and command/config enums, segment MMU macros (`ROGUE_FW_SEGMMU_*`), bootloader addresses/limits, coremem address helpers, and processor ID/version constants.
- Dependencies/integration: includes `linux/bits.h` and `linux/types.h`; this header is the low-level bridge between the GPU driver and the META FW CPU/MMU/boot process.
- Risks/study notes: one macro appears suspicious in the visible text, `META_CR_PERF_COUNT_THR_1 (0x2 << META_CR_PERF_COUNT_THR_1)`, which self-references rather than shifting by `..._THR_SHIFT`; if copied literally, that merits scrutiny. More broadly, many constants are hardware encoding values rather than abstractions, so consumers must preserve exact bit semantics.
