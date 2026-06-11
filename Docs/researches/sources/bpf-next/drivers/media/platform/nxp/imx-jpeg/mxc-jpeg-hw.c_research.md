# Research: sources/bpf-next/drivers/media/platform/nxp/imx-jpeg/mxc-jpeg-hw.c

Source group: `group-002192-356d584e3a95`
Grouped report: `Docs/researches/groups/group-002192-356d584e3a95_research.md`

## `sources/bpf-next/drivers/media/platform/nxp/imx-jpeg/mxc-jpeg-hw.c`
- **Purpose:** Low-level helper layer for programming the i.MX JPEG wrapper/CAST registers and dumping descriptor/register state for debugging.
- **Important symbols/config:** `print_descriptor_info()`, `print_cast_status()`, and `print_wrapper_info()` are debug helpers; `mxc_jpeg_enable_irq/disable_irq`, `mxc_jpeg_sw_reset`, encoder mode helpers, `mxc_jpeg_dec_mode_go`, endian/slot enable helpers, and descriptor field setters are the active programming API.
- **Dependencies:** Uses register definitions from `mxc-jpeg-hw.h` and the descriptor structure from `mxc-jpeg.h`.
- **Integration role:** Encapsulates raw register writes so the main driver can build descriptors and trigger encode/decode/config phases without open-coding wrapper offsets.
- **Risks:** Functions are intentionally thin and do little validation; callers must sequence config vs GO mode correctly and provide properly prepared descriptors. `mxc_jpeg_enable()` reads back from `reg` instead of `reg + GLB_CTRL`, relying on `GLB_CTRL == 0`.
- **Study notes:** The split between `*_mode_conf` and `*_mode_go` matters for older encoder hardware, while newer hardware uses descriptor fields filled by the main driver.
