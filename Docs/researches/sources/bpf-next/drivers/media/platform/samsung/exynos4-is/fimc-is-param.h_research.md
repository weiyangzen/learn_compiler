# Research: sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-is-param.h

Source group: `group-002210-34cd4b755750`
Grouped report: `Docs/researches/groups/group-002210-34cd4b755750_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-is-param.h`
Purpose: complete shared-memory schema and constant set for FIMC-IS parameter/tuning/status regions. Important symbols/configuration: parameter bit enum, command/format/order enums, dozens of packed parameter structs, `is_param_region`, tuning structs, EXIF/frame/face-detection result structs, shared/debug regions, and `DMA2_OUTPUT_ADDR_ARRAY_OFFS`. Dependencies: used throughout `fimc-is.*`; layout is effectively firmware ABI. Integration role: defines the binary memory contract stored in the coherent firmware memory region. Risks/study notes: structure packing and exact field order are critical; `fimc_is_set_param_bit()` in `fimc-is.h` only sets bits in the first bitmap word, while this header defines parameters extending past 31, so callers must handle the second word explicitly as `fimc-is-param.c` does.
