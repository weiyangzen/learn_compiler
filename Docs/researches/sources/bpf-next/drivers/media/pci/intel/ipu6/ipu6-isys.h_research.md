# Research: sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys.h

Source group: `group-002166-ee7817d796ea`
Grouped report: `Docs/researches/groups/group-002166-ee7817d796ea_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-isys.h`
- Purpose: public internal header for ISYS core state, limits, queue sizes, watermark structs, and firmware-message pool types.
- Key symbols/config: defines stream/queue sizing (`IPU6_ISYS_MAX_STREAMS`, send/recv queue sizes, image bounds), SRAM granularity variants, `struct isys_iwake_watermark`, and the master `struct ipu6_isys`; `struct isys_fw_msgs` is the DMA-backed union used for both frame and stream config firmware commands.
- Dependencies/integration/risks: ties together bus-device, media-device, MMU, CSI-2, video, and firmware layers; `need_reset` is a cross-cutting fault flag checked on open and on PM close; this header encodes several ABI-relevant limits that must remain aligned with firmware/platform data.
