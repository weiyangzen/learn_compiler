# Research: sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys-video.h

Source group: `group-002166-ee7817d796ea`
Grouped report: `Docs/researches/groups/group-002166-ee7817d796ea_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys-video.h`
- Purpose: shared types and APIs for ISYS video nodes and multi-queue stream state.
- Key symbols/config: `struct ipu6_isys_stream` models a firmware stream/VC with mutexes, completions, output-pin queue map, SOF sequence cache, and queue list; `struct ipu6_isys_video` is the per-node object with formats, stream pointer, CSI-2 binding, and watermark state; `struct ipu6_isys_pixelformat` defines the format conversion contract used throughout.
- Dependencies/integration/risks: included by queue and isys core headers, so it is the central type hub; `IPU6_ISYS_OUTPUT_PINS` and `IPU6_ISYS_MAX_PARALLEL_SOF` are firmware-facing sizing limits; stream sequencing logic assumes only two parallel SOF timestamps are needed.
