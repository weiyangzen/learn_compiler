# Research: sources/bpf-next/arch/parisc/kernel/perf_images.h

Source group: `group-000804-404d12144bf7`
Grouped report: `Docs/researches/groups/group-000804-404d12144bf7_research.md`

## `sources/bpf-next/arch/parisc/kernel/perf_images.h`
- Purpose: built-in performance-monitor configuration images for the legacy perf driver, covering both Onyx/PCX-U (`onyx_images`) and Cuda/PCX-W (`cuda_images`) interfaces.
- Important symbols/configuration: `PCXU_IMAGE_SIZE`, `PCXW_IMAGE_SIZE`, the two large `__ro_after_init` image tables, and comments describing each image’s intended counter meanings. The arrays are indexed by image ID chosen in `perf_write()`.
- Dependencies: included only by `perf.c`; image sizes and ordering must match that driver’s CPU-interface selection and `MAX_*_IMAGES` expectations from other headers.
- Integration role: these tables are the trusted payloads written into RDRs/Runway state instead of accepting arbitrary user-provided hardware images, which reduces risk of hanging the CPU.
- Risks: opaque binary-like constants are hard to verify; correctness depends on exact correspondence with the RDR layout tables and write masks in `perf.c`; some comments explicitly limit images to 32-bit applications or shared-library cases.
- Study notes: the most useful information is in the comments above each image, not the constants themselves. For research, map an image comment to the driver’s selection logic rather than trying to decode the raw words first.
