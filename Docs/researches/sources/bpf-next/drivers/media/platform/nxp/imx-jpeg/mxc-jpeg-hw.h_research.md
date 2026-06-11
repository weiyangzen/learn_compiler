# Research: sources/bpf-next/drivers/media/platform/nxp/imx-jpeg/mxc-jpeg-hw.h

Source group: `group-002192-356d584e3a95`
Grouped report: `Docs/researches/groups/group-002192-356d584e3a95_research.md`

## `sources/bpf-next/drivers/media/platform/nxp/imx-jpeg/mxc-jpeg-hw.h`
- **Purpose:** Register map, field macros, image-format enum, and low-level helper declarations for the i.MX JPEG wrapper/CAST block.
- **Important symbols/config:** Defines wrapper registers (`GLB_CTRL`, `COM_STATUS`, buffer/image/stream registers), CAST status/control aliases, slot register layout via `MXC_SLOT_OFFSET()`, and `enum mxc_jpeg_image_format` values consumed in descriptors.
- **Dependencies:** Includes `mxc-jpeg.h`, so it sits between register-level helpers and the higher-level core structures.
- **Integration role:** Codifies the hardware-visible descriptor/register ABI used by both `mxc-jpeg-hw.c` and `mxc-jpeg.c`.
- **Risks:** Several fields are magic constants/macros rather than typed enums; misuse can silently program the wrong wrapper bits. Comments note some areas are “TBD”, especially IRQ field definitions.
- **Study notes:** `GLB_CTRL_CUR_VERSION()` is the visible hardware-version discriminator used later to pick encoder configuration strategy.
