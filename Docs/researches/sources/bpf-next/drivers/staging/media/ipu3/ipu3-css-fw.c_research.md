# Research: sources/bpf-next/drivers/staging/media/ipu3/ipu3-css-fw.c

Source group: `group-003335-a5724b2b0bb0`
Grouped report: `Docs/researches/groups/group-003335-a5724b2b0bb0_research.md`

## `sources/bpf-next/drivers/staging/media/ipu3/ipu3-css-fw.c`
Purpose: firmware file loader, validator, DMA copier, and small helper layer for extracting per-binary parameter blocks.

- Important functions: `imgu_css_fw_init()` requests firmware with three fallback names, validates the file header and every binary descriptor, records bootloader/SP binary indices, and DMA-copies each blob into device-mapped memory. `imgu_css_fw_cleanup()` frees those mappings and releases the firmware object. `imgu_css_fw_pipeline_params()` bounds-checks a parameter descriptor and returns an in-blob pointer. `imgu_css_fw_obgrid_size()` computes per-binary obgrid allocation size from internal frame dimensions and stripe count. `imgu_css_fw_show_binary()` emits debug summaries for ISP binaries.
- Dependencies: Linux firmware and memory APIs, plus local CSS/DMAMAP headers and the ABI definitions from `ipu3-css-fw.h`/`ipu3-abi.h`.
- Validation behavior: the loader checks overall header size, binary count bounds, program-name offsets, blob size consistency, per-type firmware control offsets against `css->iomem_length`, ISP mode/stripe count/format bounds, block dimensions, and memory-offset table reachability. Invalid inputs take the common `bad_fw` path and abort with `-ENODEV`.
- Integration role: this is the entry point from the runtime CSS object to the on-disk firmware schema. On success it populates `css->fwp`, `css->fw`, `css->binary`, `css->fw_bl`, and `css->fw_sp[]`, enabling later code to locate parameter memories and boot the SP/ISP cores.
- Risks: `imgu_css_fw_pipeline_params()` only warns on size mismatch and accepts larger-than-expected firmware parameter slots, so consumers must still know the exact struct they expect. All pointer math is driven by firmware-provided offsets; the code guards many cases, but correctness still depends on the firmware header schema staying synchronized with `ipu3-css-fw.h`.
- Study notes: `imgu_css_fw_init()` is the best entry point for understanding the firmware file format in practice, because it exercises almost every field from `struct imgu_fw_info` that matters during boot.
